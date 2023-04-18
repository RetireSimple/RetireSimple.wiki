***NOTE: As of v1.2 of the engine, there are optimizations to how analysis modules are implemented. If you choose to work with a "legacy" version of this software, [see here for the legacy version of this documentation](Analysis-Modules-Legacy-Implementation)***

In essence, analysis modules are methods that have an investment module type as a parameter and return an `InvestmentModel` object. This allows for a great deal of flexibility in allowing for new analysis methods to be implemented for specific investment types.

The mechanism for having investments find modules and run them uses .NET reflection to find the correct analysis method based on metadata and names. This means there are a few steps to create a proper analysis module:

- The analysis module must be a static method
- The analysis module should return an `InvestmentModel` object
- The analysis module must have two parameters:
  - The first parameter must have the type of investment that the analysis operates on. See [Investment Modules](Investment-Mdoule) for more information.
  - The second parameter must be an `OptionsDict`, which is used as an immediate override of analysis configuration
- The analysis module should have an `AnalysisModule` applied to it.
  - This attribute has a required parameter which is the name of the investment module that the analysis module will support.

Here is a rough example of a method signature that would be recognized as an Analysis Module:

```csharp
[AnalysisModule("StockInvestment")]
public static InvestmentModel ExampleStockAnalysis(StockInvestment investment, OptionsDict options) {
	//Do Analysis
}
```

Because analysis modules are resolved at runtime, you can put this declaration in any publicly accessible class. **We recommend putting it in a class in the `RetireSimple.Engine.Analysis` for organizational and memory usage purposes**

## Some Caveats

There are some important notes here that must be accounted for when implementing analysis modules:

- `InvestmentModels` lose the information about which analysis was performed on them. The best way to access this information is to see the `AnalysisType` property of the investment related to the model
- All analysis delegates should only pass the required information for analysis either through the investment or through the `options` dictionary. A relevant example is when trying to account for expenses in the resulting model; The list of expense objects should be serialized and placed into the dictionary, and then the analysis method should deserialize it when needed.
- All analysis modules should fully populate the `InvestmentModel` object. If the analysis module does not have a value for a property, it should be set to `null` or `0` as appropriate.
- We internally resolve analysis modules by the name of the method. This means that changing names of analysis modules are discouraged without implementing some type of migration that changes the internally stored names to the new expected form.

## Example Module

```csharp
[AnalysisModule("StockInvestment")]
public static InvestmentModel TestAnalysis(StockInvestment investment, OptionsDict options) {
	var value = investment.StockPrice * investment.StockQuantity;

	return new InvestmentModel() {
		InvestmentId = investment.InvestmentId,
		MaxModelData = new List<decimal>() {
			value,
			2M * value,
			4M * value
		},
		MinModelData = new List<decimal>() {
			value,
			0.5M * value,
			0.25M * value
		}
		AvgModelData = new List<decimal>(){
			value,
			value,
			value
		}
	};
}
```

### Adding New Analysis Using Existing Analysis Modules (Layering)

Depending on the analysis, it may be desired to use results from an existing analysis module and apply some "transformation" to the data to achieve the result. For example, a new module for stock analysis that uses a Monte Carlo Simulation but applies inflation to the results could first run the simulation, then modify the resulting values to account for inflation.

```csharp
[AnalysisModule("StockInvestment")]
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

