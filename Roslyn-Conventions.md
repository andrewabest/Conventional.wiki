## To install from NuGet

    Install-Package Best.Conventional.Roslyn

### Sample Usage

```c#
ThisCodebase
    .MustConformTo(RoslynConvention.IfAndElseMustHaveBraces)
    .WithFailureAssertion(Assert.Fail);
```

### Supplied Roslyn Conventions

- If and Else must have braces