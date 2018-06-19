A method marked with the **SetupFixture** attribute will be run once before any tests in the fixture class are run.  

**Note:** _If more than one method is decorated with this attribute the first method found will be executed (not recommended!)._

### Examples
```
[TestFixture]
TMyTestFixture = class
  [SetupFixture]
  procedure SetupFixture;
  [Test]
  procedure Test_That_Something_Works;
...
```