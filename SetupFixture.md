The SetupFixture method is run once (before any tests in the same class are run). It can be any method which is decorated with the [SetupFixture] attribute.

```
type
  TTestSomething = class
  [SetupFixture]
   procedure SetupFixture;
  [Test]
  procedure Test_That_Something_Works;
...
```