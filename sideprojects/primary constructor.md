# Primary constructors

C# 12 introduced *Primary Constructors*, which combine class definition and constructor method. Primary constructors offers a concise syntax that can be beneficial in some cases. We haven’t yet addressed *Dependency Injection*, but primary constructors reduces the amount of code involved in those cases. 

Primary constructors work by adding a parameter list immediately following the class declaration. The parameters added are in scope throughout the whole class. You can save them as fields or properties, if that is needed. Check out the documentation on Microsoft Learn:

https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/primary-constructors

