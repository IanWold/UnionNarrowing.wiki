This wiki is the full reference for what `UnionNarrowing` does, for anyone who needs to check a specific behavior. For installation and a quick tour, see the [README](https://github.com/IanWold/UnionNarrowing#readme).

- [Diagnostics](Diagnostics): every diagnostic ID the package reports or suppresses, and how to change their severity
- [Suppressions](Suppressions): exactly when CS8509, CS8846, CS8655, CS8847, IDE0072 and IDE0010 are suppressed
- [Analyzers](Analyzers): what each analyzer reports, and each code fix

Examples use this union, plus an `IFlier` interface that only `Bird` implements:

```csharp
public record Cat(string Name);
public record Dog(string Name);
public record Bird(string Name);

public union Pet(Cat, Dog, Bird);
```

For worked examples, see the tests in [UnionNarrowing.Tests](https://github.com/IanWold/UnionNarrowing/tree/main/UnionNarrowing.Tests), where every switch is marked `/*suppressed*/` or `/*warns*/`.
