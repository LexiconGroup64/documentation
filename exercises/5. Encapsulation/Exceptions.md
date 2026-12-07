# Exceptions 

## Parse issues
Write a method that takes a string as parameter and returns a list of numbers in order of highest to lowest. 

Use a string method to transfer the string into an array. Each string value is expected to contain a number that could be parsed to an int type. Use Int.Parse when translating each string in the array to an int in a list. 

Use the try-catch pattern when translating string to int. Check for FormatException and if caught, write “Entry discarded” to the Console. 

Return the array of successfully parsed numbers. 

## File path issue
Add a WordsFile class.

It should have three properties:
- a string array
- a bool
- a string

Write a method that takes a file path as a string parameter and returns a WordsFile object. 

The file path should be used to read text from a file on the computer. The text file is expected to be a comma separated text. 

```csharp
string commaSeparatedText = "";
using (StreamReader getText =  new StreamReader(filePathParameter))
{
	commaSeparatedText = getText.ReadToEnd();
}
```

When read, make a string array out of the words separated by the commas (the commas should be discarded.)

Use the try-catch pattern for looking up the file with the file path. Catch if the file is not found. If so, set the bool to false and set the string to “File not found” . 

If no problem is catched, set the bool to true and set the string to “Success”.

**In this case you will have to figure out where in your solution folder the .txt file needs to be and how the StreamReader can locate it. This can be hard.**
