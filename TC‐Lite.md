The TC-Lite framework is currently under development. This wiki describes our vision and design.

TC-Lite will be a lightweight test framework in the spirit of the original NUnitLite, which
was released in 2013 and later merged into the larger NUnit framework.

It aims to provide a very simple approach to testing in which a single test assembly is
written in the form of a console application, referencing only the test framework and the
software being tested. This allows tests to be deployed very easily by copying a few files.

The TC-Lite assembly will contain both the test framework and a console runner. The executable
test assembly will invoke the runner from it's `Main()` with a single line of code, as follows:

```
public int Main(string[] args)
{
    return TestRunner.Execute(args);
}
```
