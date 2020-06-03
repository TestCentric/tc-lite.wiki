The TC-Lite assembly will contain both the test framework and a console runner. The executable
test assembly will invoke the runner from it's `Main()` with a single line of code, as follows:

```
public int Main(string[] args)
{
    return TestRunner.Execute(args);
}
```
