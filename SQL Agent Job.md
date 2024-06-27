[Asynchronous T-SQL Execution Without Service Broker - CodeProject](https://www.codeproject.com/articles/29356/asynchronous-t-sql-execution-without-service-broke)
Quite often, SQL Server developers need to execute long running SQLs such as updates, inserts, bulk inserts, index creation, and other non-query types of T-SQL. At the end, the total execution time will be a sum of each SQL’s execution time. With such powerful multi-processors, SQL Server developers do not utilize that power
```sql
EXEC msdb.dbo.sp_add_job  
   @job_name = N'MakeDailyJob',   
   @enabled = 1,   
   @description = N'Procedure execution every day' ; 

EXEC msdb.dbo.sp_add_jobstep  
   @job_name = N'MakeDailyJob',   
   @step_name = N'Run Procedure',   
   @subsystem = N'TSQL',   
   @command = 'exec BackupFromConfig';

EXEC msdb.dbo.sp_add_schedule  
   @schedule_name = N'Everyday schedule',   
   @freq_type = 4,  -- daily start
   @freq_interval = 1,
   @active_start_time = '230000' ;   

EXEC msdb.dbo.sp_attach_schedule  
   @job_name = N'MakeDailyJob',  
   @schedule_name = N'Everyday schedule' ;

EXEC msdb.dbo.sp_add_jobserver  
   @job_name = N'MakeDailyJob',  
   @server_name = @@servername ;
```


![Pasted image 20240419204939](media/Pasted%20image%2020240419204939.png)


Ở đây để giảm chi phí thời gian tạo job ta chỉ tạo 1 job còn 1 lệnh SP sẽ chạy trực tiếp. Vì job chạy bất đồng bộ nên việc chạy sp trên job không cản trở lệnh tiếp theo chạy SP đó nhưng mà nhớ là các lệnh tiếp theo vẫn chạy theo cơ chế tuần tự.
Một điểm khó chịu là SP chạy sau job sẽ không có thể hiện số liệu về cho SP điều kiển cơ chế song song này. 
![Pasted image 20240422044743](media/Pasted%20image%2020240422044743.png)

Vậy nếu 2 thread lệnh này đều mong muốn trả về kết quả là một bảng dữ liệu vậy làm sao để tổng hợp chúng lại? 
Với trường hợp lý tưởng câu lệnh song song thực hiện xong trước và trả về dữ liệu thì khi câu lệnh còn lại theo cơ chế tuần tự thực hiện xong thì dữ liệu tổng hợp là đầy đủ. Tuy nhiên nếu câu lệnh theo tuần tự thực hiện xong trước thì nó sẽ vướng mắc khi trả về dữ liệu vì câu lệnh chạy song song chưa thực hiện xong, mà theo cơ chế tuần tự việc tổng hợp dữ liệu thực hiện sau khi câu lệnh SP theo cơ chế tuần tự thực hiện xong. Vậy đâu là giải pháp vì ta không biết thời gian chờ mỗi máy chủ vì là thời gian ở runtime?
# Tổng hợp dữ liệu từ các câu truy vấn trong song 
Vì mỗi process chạy với một role process id khác nhau nên việc dùng dữ liệu tổng hợp từ bảng ảo cục bộ sẽ không cho process id từ job thêm dữ liệu cho bảng dùng chung 
=> phải dùng bảng ảo toàn cục (tên bảng với prefix là `##`)


```sql
WAITFOR DELAY '00:00:02';
while exists (select * from msdb.dbo.sysjobs j 
                inner join msdb.dbo.sysjobactivity a on j.job_id = a.job_id 
                where name = 'My Other Job' 
                and stop_execution_date is null and start_execution_date is not null)
begin
    WAITFOR DELAY '00:00:02';   
end
```

```sql
exec msdb.dbo.sp_start_job @job_name = 'Name of job to run';
 
declare @job_failed bit,
    @job_start_time datetime,
    @job_complete_time datetime;
 
exec dbo.usp_WaitForJobToFinish @job_name = 'Name of job to run',
    @job_timeout_minutes = 60,
    @job_failed = @job_failed output,
    @job_start_time = @job_start_time output,
    @job_complete_time = @job_complete_time output;
 
if @job_failed = 1
begin
       raiserror ('Job failed', 16, 1);
end
```


```sql
create procedure dbo.usp_WaitForJobToFinish
(
       @job_name sysname,
       @job_timeout_minutes INT = 60,
       @job_failed BIT = 0 OUTPUT,
       @job_start_time datetime = null output,
       @job_complete_time datetime = null output
)
AS
set nocount on;
 
-- Brief wait to let job system stabilize.
waitfor delay '0:00:05';
  
if not exists (select * from msdb.dbo.sysjobs j where j.name = @job_name)
begin
    return;
end
 
declare @timeoutTime datetime = dateadd(minute, @job_timeout_minutes, getdate());
 
DECLARE @xp_results TABLE
(
                     job_id                UNIQUEIDENTIFIER NOT NULL,
                     last_run_date         INT              NOT NULL,
                     last_run_time         INT              NOT NULL,
                     next_run_date         INT              NOT NULL,
                     next_run_time         INT              NOT NULL,
                     next_run_schedule_id  INT              NOT NULL,
                     requested_to_run      INT              NOT NULL,
                     request_source        INT              NOT NULL,
                     request_source_id     sysname          COLLATE DATABASE_DEFAULT NULL,
                     running               INT              NOT NULL,
                     current_step          INT              NOT NULL,
                     current_retry_attempt INT              NOT NULL,
                     job_state             INT              NOT NULL
);
 
/* Values for "job_state":
              0 = Not idle or suspended
              1 = Executing
              2 = Waiting For Thread
              3 = Between Retries
              4 = Idle
              5 = Suspended
              [6 = WaitingForStepToFinish]
              7 = PerformingCompletionActions
*/
 
DECLARE @can_see_all_running_jobs INT = 1;
DECLARE @job_owner sysname = SUSER_SNAME();
DECLARE @job_state INT = 0;
 
WHILE @job_state != 4
BEGIN
       DELETE @xp_results;
 
       INSERT INTO @xp_results
       EXECUTE master.dbo.xp_sqlagent_enum_jobs @can_see_all_running_jobs, @job_owner;
 
       SELECT @job_state = x.job_state
       FROM @xp_results x
       JOIN msdb.dbo.sysjobs j ON j.job_id = x.job_id
       WHERE j.name = @job_name;
 
       IF GETDATE() > @timeoutTime
       AND @job_timeout_minutes > 0
       BEGIN
              RAISERROR('Timeout expired', 16, 1);
              RETURN;
       END
 
       IF @job_state != 4
       BEGIN
              WAITFOR DELAY '0:00:05';
       END
END
 
SELECT TOP (1) @job_failed = CASE WHEN jh.run_status = 0 /* Failed */ THEN 1 ELSE 0 END,
    @job_start_time = msdb.dbo.agent_datetime(jh.run_date, jh.run_time),
    @job_complete_time = dateadd(second, jh.run_duration, msdb.dbo.agent_datetime(jh.run_date, jh.run_time))
FROM msdb.dbo.sysjobs j
JOIN msdb.dbo.sysjobhistory jh ON jh.job_id = j.job_id
WHERE j.name = @job_name
and jh.step_id = 0
ORDER BY jh.run_date DESC, jh.run_time DESC;
GO
```



```sql
while (select count(*) from msdb.dbo.sysjobs_view job
         inner join msdb.dbo.sysjobactivity activity
         on (job.job_id = activity.job_id)
         where run_Requested_date is not null 
         and stop_execution_date is null
         and job.name like  '%_Card360_peter_jobs_%')>=30
  waitfor delay '0:0:2'
 end
```
Other way to check this 
[sql server - how to know status of currently running jobs - Stack Overflow](https://stackoverflow.com/questions/18445825/how-to-know-status-of-currently-running-jobs)


Vơi việc thực hiện các công việc trên msdb để tạo job và chạy các truy vấn song song 
=> Cần cấp quyền này cho phân quyền ngân hàng trên db msdb 
SQLAgentOperatorRole

Với việc thực hiện tạo job từ login của người dùng sẽ gặp khó khăn khi phải khi sql server không cho phép người dùng xóa job của người dùng khác nếu muốn làm vậy phải cấp quyền `sysadmin` để có thể xóa job, tạo job mới và thêm job step 
> Job step là một câu lệnh để thực hiện một công việc nhất định. Mỗi job có thể có nhiều job step. Với bài toán hiện tại chỉ cần 1 job là đủ.

Vậy cần cấp quyền sysadmin để thực hiện truy vấn song song. Nhưng nếu mà cấp quyền này cho từng login của người dùng sẽ tốn công. Nên ta có thể cấp quyền này cho tài khoản hỗ trợ kết nối (HTKN) 
![Pasted image 20240520150651](media/Pasted%20image%2020240520150651.png)