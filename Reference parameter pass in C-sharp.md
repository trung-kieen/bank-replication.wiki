There's no need to remove the object from the list and re-insert it (very inefficient). Objects are reference types. Once you have a reference to the object, just update the object as it is one and the same as the object in the list
```csharp
var itemIndex = listObject.FindIndex(x => x == SomeSpecialCondition());
var item = listObject.ElementAt(itemIndex);
item.SomePropYouWantToChange = "yourNewValue";
```