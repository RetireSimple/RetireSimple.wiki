RetireSimple was designed for modularity and extensibility. The following documents how to define modules and how they interact with other parts of the system.

# Type Aliases

To make some method signatures shorter but still convey the purpose of the types, we define the following global aliases (through C# 10 Global Usings):

```csharp
using OptionsDict = Dictionary<string,string>
using DataList = List<(double,double)>
```

# Investment Modules

One of the core types of modules are investment modules, which represent a single investment asset. They should not be confused with investment vehicles, which are a collection of investment modules and are described in the [Investment Vehicle Modules](#investment-vehicle-modules) section. All investment modules extend the [`InvestmentBase`](https://github.com/rhit-westeraj/RetireSimple/blob/766679257611d356443fe634d8db0a639aad6d5c/RetireSimple.Backend/DomainModel/Data/Investment/InvestmentBase.cs) abstract class, which contains the following items of interest (this is a paraphrase of the class ):

```csharp
public abstract class InvestmentBase {
	public int InvestmentId { get; set; }
	public string InvestmentType { get; set; }
	public OptionsDict InvestmentData { get; set; } = new OptionsDict();
	public string? AnalysisType { get; set; }

	public abstract void ResolveAnalysisDelegate(string analysisType);
	public abstract InvestmentModel InvokeAnalysis();
}
```

Some explanation of these properties/methods:

- `InvestmentId` serves effectively as a primary key for the investment module. This is for creating `InvestmentModel`s in analysis modules as there is a referential integrity constraint in that object.
- The `InvestmentType` is used as a "discriminator" by Entity Framework to differentiate types of investments while storing them in the same table in the database via Table-Per-Hierarchy (TPH) inheritance. All extending subclasses must set this property to a unique value, and need to configure the EF discriminator to recognize the value.
- `InvestmentData` serves as a way to easily serialize/deserialize information to and from the database regardless of the investment type. Since all extending subclasses of `InvestmentBase` will inherit the same EF model configuration, this means that we can guarantee a (relatively) consistent database schema for all investment types. This does mean that all investments should implement properties that interact with this dictionary for any data that should be saved.
- `ResolveAnalysisDelegate` is a method that each investment type must implement to define the specific type of analysis delegates that can be used with the investment. This also sets the `AnalysisType` property for the investment so that when loading from the database the correct analysis delegate can be resolved on object construction. This method can also be called post-construction to change the analysis module used.
- `InvokeAnalysis` is an abstract stub that is used to invoke the analysis delegate stored in a subclass.

>***NOTE***
> In its current implementation, assigning analysis to investments and invoking them is not optimally polymorphic given that resolution of the corresponding analysis delegate in `ResolveAnalysisDelegate` based on a string and not a type. There are also some possible issues with how generic delegates work that require each class to override the `InvokeAnalysis` stub. The latter does provide some flexibility by allowing for the `Investment` object itself to modify the `InvestmentModel` returned by the analysis delegate before passing this to the caller, but this is discouraged as it adds responsibility to the `Investment` to also provide the correct analysis rather than only the delegate. These are important caveats of the  of the current implementation and may be changed in the future using Reflection (currently a low-priority issue -> [#51](https://github.com/rhit-westeraj/RetireSimple/issues/51)).

## Adding Investment Modules

For clarification, we use the following terminology to identify

Below are the common steps (in suggested order) to adding a new investment module:

1. For any information that would bee needed to analyze an investment, create a C# property with the getter and setter retreiving/storing information in the `InvestmentData` dictionary. This ensures that the information is serialized/deserialized properly in the database.
	- It is also recommeneded to add the `JsonIgnore` and `NotMapped` attributes to ensure that data isn't copied twice during JSON serialization or in the EF model. Those fields should be accessed as a key of the `InvestmentData` dictionary.
2. Add a field (not property) for a nullable `AnalysisDelegate` using this class as the generic type. This is the delegate that will be used to invoke the analysis module.
    - Similar to other properties that are added to this class, the `JsonIgnore` and `NotMapped` attributes should be added to this field. This prevents a separate issue related to serializing delegates.
3. Implement a constructor with one parameter extending the base constructor, which setting the `InvestmentType` property to a unique value and calling `ResolveAnalysisDelegate` with the specified input parameter.
   - This constructor is important as it is used by EF to construct the object from the database.
4. Implement the `ResolveAnalysisDelegate` method to set the `AnalysisType` property and assign the `AnalysisDelegate` field to the correct delegate. This method should also be called in the constructor.
   - At least one Analysis Module that accepts investments of the implemented type **should** exist to prevent possible complications related to step 5, although this is enforced purely as a design contract.
5. Implement the `InvokeAnalysis` method to invoke the `AnalysisDelegate` field against an instance of `this` and return the result.
6. Add to the discriminator configuration in the `InvestmentBaseConfiguration.Configure()` method to recognize the `InvestmentType` value set in step 3.
   - This can be found below `InvestmentBase` in the `InvestmentBase.cs` file.
7. Add a new EF migration to update the database schema to include the new investment type.
   - This can be done by running `dotnet ef migrations add <MigrationName>` in the `RetireSimple.Backend` directory. See the [EF Core documentation](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli) for more information about migrations.

The example below is a abbreviated but annotated version how `StockInvestment` is implemented:

```csharp
//======================
//StockInvestment.cs
//=====================
public class StockInvestment : InvestmentBase {

	// Step 1. Add Relevant Data Properties
	[JsonIgnore]
	[NotMapped]
	public decimal StockPrice {
		get => decimal.Parse(this.InvestmentData["stockPrice"]);
		set => this.InvestmentData["stockPrice"] = value.ToString();
	}

	/* ... */

	//2. Add nullable field for typed AnalysisDelegate
	[NotMapped]
	[JsonIgnore]
	public AnalysisDelegate<StockInvestment>? Analysis;

	//3. Implement constructor extending base constructor
	public StockInvestment(String analysisType) : base() {
		InvestmentType = "StockInvestment";
		ResolveAnalysisDelegate(analysisType);
	}

	//4. Implement ResolveAnalysisDelegate
	public override void ResolveAnalysisDelegate(string analysisType) {
		switch(analysisType) {
			//Change Analysis to the correct delegate
		}
		//Overwrite The current Analysis Delegate Type
		this.AnalysisType = analysisType;
	}

	//5. Implement InvokeAnalysis
	public override InvestmentModel InvokeAnalysis(OptionsDict options) => Analysis(this, options);
}


//======================
//InvestmentBase.cs
//=====================
public class InvestmentBaseConfiguration : IEntityTypeConfiguration<InvestmentBase> {

	/* ... */

	public void Configure(EntityTypeBuilder<InvestmentBase> builder) {

		/* ... */

		//6. Add Discriminator Configuration
		builder.HasDiscriminator(i => i.InvestmentType)
				.HasValue<StockInvestment>("StockInvestment")
				//More HasValue<>() calls should follow for each investment type;

		/* ... */
	}
}
```

### Extending an Existing Investment Type

Extension of an existing investment type is useful when implementing a new type of investment that shares a similar structure to an existing type. For example, if implementing a `GrowthStockInvestment` module that represents stocks focused on growth, the it makes sense for it to extend the existing `StockInvestment` class.

The steps for extending an existing investment type are similar to the steps for adding a new investment type, but with a few key differences:

1. The constructor should call the base constructor with the `InvestmentType` value of the base class.
2. The new class should extend the extended class rather than `InvestmentBase`.
3. `ResolveAnalysisDelegate` should support any analysis types that are supported by the base class on top of the extending class.
4. A separate discriminator configuration must be added in the `InvestmentBaseConfiguration.Configure()` method for the new class.

### Video Example

Here is a recorded (uncut) meeting of our team going through the process of implementing a module. There are some portions that are more about C#, EF, and the design of the project, but it is very informative and does encompass the entire process.

[![Example Video](https://i9.ytimg.com/vi_webp/8s_-rRPOyjk/mq2.webp)](https://youtu.be/8s_-rRPOyjk)


# Analysis Modules

In essence, analysis modules are methods that have an investment module type as a parameter and return an `InvestmentModel` object. This allows for a great deal of flexibility in allowing for new analysis methods to be implemented for specific investment types. Investment Modules will define a delegate type so that analysis modules matching the delegate signature can be used for that investment type.

For a certain analysis module to work with a certain investment type, it must match the specific `AnalysisDelegate` signature for that investment class. This also means by basic OOP inheritance rules, that the analysis module must support subclasses of the investment type. This should not be a general problem but should be expected during implementation.

Because Analysis modules must match the requisite `AnalysisDelegate` signature, all analysis modules must have a method dignature similar to the following:

```csharp
	public static InvestmentModel AnalysisMethod(InvestmentType investment, OptionsDict options) {
	//Do Analysis
}
```

## Some Caveats

There are some important notes here that must be accounted for when implementing analysis modules:

- `InvestmentModels` lose the information about which analysis was performed on them. The best way to access this information is to see the `AnalysisType` property of the investment reltated to the model
- All analysis delegates should only pass the required information for analysis either through the investment or through the `options` dictionary. A relevant example is when trying to account for expenses in the resulting model; The list of expense objects should be serialized and placed into the dictionary, and then the analysis method should deserialize it when needed.
- All analysis modules should fully populate the `InvestmentModel` object. If the analysis module does not have a value for a property, it should be set to `null` or `0` as appropriate.
- Each analysis module should target one investment module directly. However, caution should be taken as  any extending investment module would also be supported by the analysis module. This is purely a design contract and should be enforced by the developer.

## Adding Analysis Modules

Because analysis modules are just methods, adding a new analysis module is fairly straightfoward:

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

# Investment Vehicle Modules

Investment vehicles modules are effectively a specialized type of investment module. We make this distinction however because allowing the `InvestmentBase` type to contain a list of itself can cause complications in the general model schema, and in reality such a list would not make sense. For example, a `StockInvestment` would not contain a list of other `StockInvestment` objects, nor would any `InvestmentVehicle` contain instances of itself.

## Investment Vehcile Analysis

A core difference between investments and investment vehicles in regards to analysis is that each type of investment vehicle must define their own analysis rules.
TODO - Update this may change???

## Adding Investment Vehicle Modules

# Visualization Modules

NOTE this will not be documented until the frontend has been more elaborated upon
