

### Don't mix tested (production) code and test code (tests) in a project.
* Test code is separated from production code at project level.
* We can deploy production code into production environment without tests.
* It is easier to switch between "coder" and "tester" hat on.


### Have a test project per a project with production code.
* Mixing tests for many tested project into a test project is confusing.

### Use prefix "Tests." for a test project.

* All test projects are logically grouped from a file-system perspective.
* As namespaces in test projects start with "Tests.", it is simple to understand that we are in context of a test project.

### Put test projects in the same folder like related production code.

* It is not needed to extend path to a test project by a sub-directory.

### Keep structure of test projects according to related tested projects.

* It speeds up looking for and maintaining test classes.

### Use a Visual Studio solution folder to group all test projects for an area.

* It makes some operations with the solution structure easier.

### Examples

File-system view:

```
├── [MyCompany.MyProject]
    ├── [MyFolder]
        ├── MyClass.cs
...
├── [Tests.MyCompany.MyProject]
    ├── [MyFolder]
        ├── MyClassTests.cs
```

Namespaces for a class and its test class:

```csharp
namespace MyCompany.MyProject.MyFolder
{
    public class MyClass
    {
        ...
    }
}

namespace Tests.MyCompany.MyProject.MyFolder
{
    [TestFixture]
    public class MyClassTests
    {
        ...
    }
}
```

_The recommendations above are just my subjective opinions. Better solutions and ideas are welcomed._
