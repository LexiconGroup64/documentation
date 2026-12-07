# XML comments

In addition to informal comments you add to your code in order to remind yourself and others about the functionality of the code under review, you can add more formalised comments tagged with XML. 

You add the XML tag after three slashes, above a class definition or above a class method. Three prominent tags are *param* for method parameter description, *returns* for method return value description and *summary* as a general class or method description.

```csharp
/// <param name="FirstName">First name of the person</param>
/// <returns>Person</returns>
///
/// <summary>
/// Text about the ...
/// </summary>
```

Interfaces are good candidates for XML comments, because the intent cannot be deduced from the implemented code. 

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/recommended-tags

