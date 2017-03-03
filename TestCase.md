The **TestCase** attribute allows you to pass values to a test function. 

It supports a _name_, a _values_ and an optional _separator_ parameter. By default the separator is `','`.

## Example
    [Test]  
    [TestCase('Case 1','1,2')]
    [TestCase('Case 2','3,4')]
    [TestCase('Case 3','5;6', ';')]
    procedure RunMeMoreThanOnce(param1 : integer; param2 : integer); 