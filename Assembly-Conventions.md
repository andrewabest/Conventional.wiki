Assembly conventions work with the `csproj` files that comprise a solution. They can be used to enforce project composition specifics, such as ensuring a set of files are always marked as embedded resources.

All assembly conventions derive from `AssemblyConventionSpecification`

### Configuration

Assembly conventions need to know the root path in which to begin searching for the project files they will apply to. To do this, simply set your solution root, and let Conventional do a recursive search from there for the first _.sln_ file it can find

```c#
KnownPaths.SolutionRoot = @"c:\projects\MySolutionRoot"
```

### Sample Usage

Strongly typed
```c#
typeof(MyType)
	.Assembly
	.MustConformTo(Convention.MustNotReferenceDllsFromTransientOrSdkDirectories)
    .WithFailureAssertion(Assert.Fail);
```

Pattern matched single assembly
```c#
TheAssembly
	.WithNameMatching("MySolution.MyProject")
	.MustConformTo(Convention.MustNotReferenceDllsFromTransientOrSdkDirectories)
    .WithFailureAssertion(Assert.Fail);
```

Pattern matched multiple assemblies
```c#
AllAssemblies
	.WithNamesMatching("*")
	.MustConformTo(Convention.MustNotReferenceDllsFromTransientOrSdkDirectories)
    .WithFailureAssertion(Assert.Fail);
```

### Supplied Assembly Conventions

- Must not reference dlls from transient or sdk directories
- Must have all files be embedded resources
- Must include all matching files in folder