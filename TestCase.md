The **TestCase** attribute allows you to pass values to a test function. 

It supports a _name_, a _values_ and an optional _separator_ parameter. By default the separator is `','`.

Each _value_ is coerced from a string to the type the test method expects. See [[Utils.pas|https://github.com/VSoftTechnologies/DUnitX/blob/master/DUnitX.Utils.pas]] for conversion functions. **(Add Page on valid string format for standard types?)**

## Example
    [Test]  
    [TestCase('Case 1','1,2')]
    [TestCase('Case 2','3,4')]
    [TestCase('Case 3','5;6', ';')]
    procedure RunMeMoreThanOnce(param1 : integer; param2 : integer); 