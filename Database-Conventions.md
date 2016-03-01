### Sample Usage

```c#
TheDatabase
    .WithConnectionString("YourConnectionString")
    .MustConformTo(Convention.AllIdentityColumnsMustBeNamedTableNameId)
    .WithFailureAssertion(Assert.Fail);
```

### Supplied Database Conventions

- All identity columns must be named tablenameId
- All tables must have a clustered index