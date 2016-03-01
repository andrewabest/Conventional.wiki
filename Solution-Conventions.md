### Sample Usage

```c#
ThisSolution
    .MustConformTo(Convention.MustOnlyContainToDoAndNoteComments)
    .WithFailureAssertion(Assert.Fail);
```

### Supplied Solution Conventions

- Must only contain Todo and Note comments
- Must only contain informative comments