### Sample Usage

Strongly typed
```c#
typeof(MyType)
	.Assembly
	.MustConformTo(Convention.MustNotReferenceDllsFromBinOrObjDirectories)
    .WithFailureAssertion(Assert.Fail);
```

Pattern matched
```c#
TheAssembly
	.WithNameMatching("MySolution.MyProject")
	.MustConformTo(Convention.MustNotReferenceDllsFromBinOrObjDirectories)
    .WithFailureAssertion(Assert.Fail);
```

### Supplied Assembly Conventions

- Must not reference dlls from bin or obj directories
- Must have all files be embedded resources
- Must include all matching files in folder