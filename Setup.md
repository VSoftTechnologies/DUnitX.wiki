A method marked with the **Setup** attribute is run before each test method in the fixture class is run.

**Note:** _If more than one method is decorated with this attribute the first method found will be executed (not recommended!)._

### Examples
```
[TestFixture]
TTestSomething = class
  [Setup]
  procedure TestSetup;
  [Test]
  procedure Test_That_Something_Works;
...
````