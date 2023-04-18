With v1.4 of the engine, an optional "API" for the notion of presets was added to improve user experience. The idea is that it provides a common set of parameter values for analysis while also allowing for the user to completely override them with a "custom preset". It is important to note that ***presets are completely optional when implementing your analysis module, but are recommended if your analysis consumes many analysis parameters***.

## Defining Presets

Presets are effectively similar to having key-value pairs in the `AnalysisOptionsOverrides` dictionary in an `Investment`. The way we distinguish these from other dictionaries is with the `AnalysisPreset` attribute on the field, which takes in a list of names that indicate which analysis modules accept the configuration provided.

Formally speaking, an analysis preset has the following requirements
- It is a ***static*** `OptionsDict` field (not property)
- That field has the `AnalysisPreset` attribute associated
  - The attribute takes in a list of names of analysis modules (i.e. `nameof(<method name>)`) that can accept the preset as a valid configuration

```csharp
	[AnalysisPreset(new string[] { nameof(StockAS.MonteCarlo) })]
	public static readonly OptionsDict DefaultStockAnalysis = new() {
		["randomVariableType"] = "Normal",
		["randomVariableMu"] = "0",
		["randomVariableSigma"] = "1",
		["randomVariableScaleFactor"] = "1",
		["simCount"] = "500000"
	};
```

There are some important rules when defining presets:
- :x: ***DO NOT*** have the property be writable. The use of the `readonly` modifier is recommended as the preset should only be used as a set of values, not a mutable collection.
- :x: ***DO NOT*** try to compose presets using other preset dictionaries. While LINQ are immutable and thus compatible with readonly collections, it also makes debugging harder when figuring out why the preset is misconfigured.
- :x: ***DO NOT*** try to have values defined for parameters that should be defined by a user. An example of such a parameter is`analysisLength`, which the user should be able to control.

## Resolving Presets For Analysis


## Getting Information About Presets