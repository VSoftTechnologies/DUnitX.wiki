The TearDownFixture method is run once (after all tests in the same class have run). It can be any method which is decorated with the [TearDownFixture] attribute.

```
type
  TTestSomething = class
  [TearDownFixture]
   procedure TearDownFixture;
  [Test]
  procedure Test_That_Something_Works;
...
```