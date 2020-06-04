The TC-Lite assembly contain both the test framework and a console runner. The test assembly 
should be created as a console exe with a `Main()` containing only a single line of code:

```
public int Main(string[] args)
{
    return TestRunner.Execute(args);
}
```

The `TestRunner` class will interpret the arguments passed in and take the required action.
By default, with no arguments, it will simply run all your tests, report the results to
the console and save them in an xml file using NUnit3 fromat.