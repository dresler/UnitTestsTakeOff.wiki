### Use `"<UnderTest>Tests"` pattern for test class name.

* It is clear what class is under test.

### Use `UnitOfWork_StateUnderTest_ExpectedBehavior` naming pattern for test methods.

* Three main parts of a test case are strictly separated - UnitOfWork, StateUnderTest, ExpectedBehavior.

* This order of the parts is the most natural for understanding the entire meaning.

### Describe business rules rather than particular cases.

* A test name for a particular case could be confusing and could miss important information. A particular case for the rule is depicted by input values or test context in the body of the test method.

> Wrong: ~~Calculate\_For123345\_ShouldReturn6~~

> Right: Calculate\_ForDiceWithOnePair\_ShouldReturnSumOfThePair

### Balance details and readability of test method names.

* Too talkative names can overload a reader with some less important details.

> Calculate\_ForDiceWithOnePair~~AndOtherDiceDifferent~~\_ShouldReturnSumOfThePair

### Examples 

A class under test:

```csharp
public class MaxPairValueCalculator
{
    public int Calculate(params int[] dice)
    {
        ...
    }
}
```

The test class and its well-named methods:

```csharp
[TestFixture]
public class MaxPairValueCalculatorTests
{
    [Test]
    public void Calculate_ForEmptyDice_ShouldReturnZero()
    {
        ...
    }

    [Test]
    public void Calculate_ForDiceWithoutAnyPair_ShouldReturnZero()
    {
        ...
    }

    [Test]
    public void Calculate_ForDiceWithJustOnePair_ShouldReturnSumOfThePair()
    {
        ...
    }

    [Test]
    public void Calculate_ForDiceWithTwoPairs_ShouldReturnSumOfTheHigherPair()
    {
        ...
    }
}

```

Wrong test method names:

```csharp
[TestFixture]
public class MaxPairValueCalculatorTests
{
    // Cryptic non-explanatory name
    [Test]
    public void TestA()
    {
        ...
    }

    // Just a piece of information (UnitOfWork), StateUnderTest and ExpectedBehavior missing
    [Test]
    public void TestCalculate1()
    {
        ...
    }

    // Just StateUnderTest
    [Test]
    public void TestNoPair()
    {
        ...
    }

    // Missing UnitOfWork
    [Test]
    public void ItShouldReturnZeroForEmptyDices()
    {
        ...
    }

    // Confusing order of ExpectedBehavior, UnitOfWork, StateUnderTest
    [Test]
    public void ReturnZeroWhenCalculatesDiceWithoutPair()
    {
    }

    // It describes a particular test case instead of the equivalence partition
    [Test]
    public void Calculate_For123345_ShouldReturn6()
    {
        ...
    }
}
```
