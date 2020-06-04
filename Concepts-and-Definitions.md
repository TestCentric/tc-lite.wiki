TC-Lite is based on a number of concepts common to various test frameworks with a few wrinkles of its own. In some cases, there are distinct choices to be made and we want to make clear which choices have been made by TC-Lite.

### Tests

A **Test** can mean many things. We use it in TC-Lite to indicate code, which may fail or succeed, with success indicating that the system under test is working as intended, at least within the scope of the particular behavior being tested. "Test" is a concept and doesn't imply any particular implementation. When we want to specify the implementation in more detail, we may refer to a "test method", "test class" etc.

A **Test Method** is a user-defined method implementing a **Test**. It may or may not have arguments and it may or may not return a value. Test Methods are distinguished by TC-Lite by means of special attributes (e.g. `[Test]`) used to mark the test method.

A **Test Class** is a class, defined by the user, which contains one or more **Test Methods**. The class implements a special kind of test, called a **TestFixture**, which contains a group of individual tests. The **TestFixture** only succeeds if all the contained tests succeed.

Other groupings or suites of tests may be viewed as tests within TC-Lite. For example a namespace containing multiple **Test Classes** may sometimes be treated as a **Test**.