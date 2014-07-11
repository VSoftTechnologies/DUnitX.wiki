The Setup method is run before every test in the same class. It can be any method which is decorated with the [Setup] attribute.

```
type
  TTestSomething = class
  [Setup]
   procedure TestSetup;
  [Test]
  procedure Test_That_Something_Works;
...
````