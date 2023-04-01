
# Analysis Modules

In essence, analysis modules are methods that have an investment module type as a parameter and return an `InvestmentModel` object. This allows for a great deal of flexibility in allowing for new analysis methods to be implemented for specific investment types. Investment Modules will define a delegate type so that analysis modules matching the delegate signature can be used for that investment type.

For a certain analysis module to work with a certain investment type, it must match the specific `AnalysisDelegate` signature for that investment class. This also means by basic OOP inheritance rules, that the analysis module must support subclasses of the investment type. This should not be a general problem but should be expected during implementation.

Because Analysis modules must match the requisite `AnalysisDelegate` signature, all analysis modules must have a method signature similar to the following:

```csharp
	public static InvestmentModel AnalysisMethod(InvestmentType investment, OptionsDict options) {
	//Do Analysis
}
```

## Some Caveats

There are some important notes here that must be accounted for when implementing analysis modules:

- `InvestmentModels` lose the information about which analysis was performed on them. The best way to access this information is to see the `AnalysisType` property of the investment related to the model
- All analysis delegates should only pass the required information for analysis either through the investment or through the `options` dictionary. A relevant example is when trying to account for expenses in the resulting model; The list of expense objects should be serialized and placed into the dictionary, and then the analysis method should deserialize it when needed.
- All analysis modules should fully populate the `InvestmentModel` object. If the analysis module does not have a value for a property, it should be set to `null` or `0` as appropriate.
- Each analysis module should target one investment module directly. However, caution should be taken as  any extending investment module would also be supported by the analysis module. This is purely a design contract and should be enforced by the developer.

## Adding Analysis Modules

Because analysis modules are just methods, adding a new analysis module is fairly straight-forward:

1. Create a new method that mathces the `AnalysisDelegate` signature for the investment type the analysis should support.
2. Modify the `ResolveAnalysisDelegate` method in the investment type to support the new analysis module.

Below is an example stub analysis module for `StockInvestment`:

```csharp
public static InvestmentModel testAnalysis(StockInvestment investment, OptionsDict options) {
	var value = investment.StockPrice * investment.StockQuantity;

	return new InvestmentModel() {
		InvestmentId = investment.InvestmentId,
		MaxModelData = new List<(decimal, decimal)>() {
			(0, value),
			(1, 2*value),
			(2, 4*value)
		},
		MinModelData = new List<(decimal, decimal)>() {
			(0, value),
			(1, new decimal(0.5) * value),
			(2, new decimal(0.25) * value)
		}
	};
}
```

### Adding New Analysis Using Existing Analysis Modules (Layering)

Depending on the analysis, it may be desired to use results from an existing analysis module and apply some "transformation" to the data to achieve the result. For example, a new module for stock analysis that uses a Monte Carlo Simulation but applies inflation to the results could first run the simulation, then modify the resulting values to account for inflation. Such an example can be seen in the `StockAS` class where this is implemented:

```csharp
public static InvestmentModel InflationAdjustedMonteCarlo(StockInvestment investment, OptionsDict options){
	var baseModel = StockAS.MonteCarlo(investment, options);

	// Then you can manipulate the model as needed
	var inflationRate = options["inflationRate"];

	baseModel.MaxModelData = baseModel.MaxModelData.Select((data) => (data.Item1, data.Item2 * (1 + inflationRate))).ToList();
	baseModel.MinModelData = baseModel.MinModelData.Select((data) => (data.Item1, data.Item2 * (1 + inflationRate))).ToList();

	// Then return that model
	return baseModel;
}
```

To some degree, this looks like a Decorator pattern, but this is very much not the case for the following reasons:

- Unlike the Decorator pattern, this is more of a functional paradigm rather than a structural one.
- There is no form of composition of analysis modules. There is no construction of analysis module objects given their nature, so composition is not possible.
- This "decoration" is decided at compile-time and cannot be changed during runtime.

Regardless, this technique is very useful when trying to construct new analysis modules from existing ones while minimizing code duplication.
