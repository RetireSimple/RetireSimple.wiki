
***NOTE: As of v1.2 of the engine, there are optimizations to how analysis modules are implemented. If you choose to work with a "legacy" version of this software, [see here for the legacy version of this documentation](Investment-Modules-Legacy-Implementation)***

One of the core types of modules are investment modules, which represent a single investment asset. They should not be confused with investment vehicles, which are a collection of investment modules and are described in the [Investment Vehicle Modules](Investment-Vehicle-Module.md) section.

# Contents of an Investment Module

Fundamentally, all investment modules extend the `Investment` class (under the `RetireSimple.Engine.Data.Base` namespace) which provides a common backbone for storing data regardless of the specific information and mechanisms to load [analysis modules](Analysis-Modules) when constructed. This lets us rely on .NET's type system and Entity Framework for most of the actions related to object storage and retrieval with minimal code and loss of data. ***However, there are some important aspects of investment modules that are mandated as a design contract to enforce semantic guarantees of the framework.***

All investment modules are expected to have the following:

- They are a class that extend the `RetireSimple.Engine.Data.Base.Investment` abstract class
  - This also means they implement the `InvokeAnalysis(OptionsDict)` abstract method
- The module's class has a nullable public property of `AnalysisModule<>`, with the type parameter being the class itself.
  - ***This is used to create the analysis module at runtime. `AnalysisModule<>` is a generic delegate type that all analysis modules supporting a specific type of investment will match***
  - i.e., The `StockInvestment` class has the property `AnalysisMethod` with the type `AnalysisModule<StockInvestment>?`.
- The class must have an `InvestmentModule` attribute associated with it. This attribute requires an argument which must be the name of the property that would hold the analysis module.
  - ***The argument to the attribute helps determine where to "mount" the analysis module at runtime***
  - i.e., The implementation of `StockInvestment` would set the analysis module to the `AnalysisMethod` property, so the attribute attached to the `StockInvestment` class would look like `[InvestmentModule(nameof(AnalysisMethod))]`
  - The use of the C# `nameof()` operator is recommended for resiliency.
- The module class must have a constructor that takes a string as a parameter, which calls the base constructor using that same parameter.
  - ***The string parameter is used by the API and Entity Framework to know which analysis module to attach when constructing the investment module***
  - i.e., the `StockInvestment` class has a constructor that looks like `public StockInvestment(string analysisType): base(analysisType){}`

## Storing Investment-Related Data

By having investment modules extend `Base.Investment`, it guarantees the existence of an `OptionsDict` property called `InvestmentData` that can store all specific information about an investment without directly knowing what investment it is. This strategy allows for all investment modules to act like a "wrapper" around `Base.Investment`. It allows for analysis modules to cleanly fetch data by property access (hence the reason for the generic delegate type) while removing the need to update the Entity Framework migration that manages the data structure whenever adding or updating investment modules. It also allows standardizing API outputs, allowing for easy interfacing without having to import every investment module type to function properly.

Explanation aside, here are the rules and recommendations related to investment-specific data:

- ***Any data that an investment module should preserve should be stored in the inherited `InvestmentData` dictionary.***
  - Because `OptionsDict` is just an alias for `Dictionary<string,string>`, it is best practice for all data that would be stored in the dictionary to be easily serialized/parsed to and from the `string` primitive.
  - The keys for storing data are defined by the creator of the module, thus there is no restriction on what kind of data you can store.
- While analysis modules can directly fetch data from `InvestmentData`, ***it is recommended to create properties that fetch and store data against a specific key in `InvestmentData`
  - This is mainly a clean code practice, as it simplifies accessing investment information in analysis modules to a simple property access rather than a long one-liner parsing information.
  - C# properties are very useful in setting custom behavior if needed for getters and setters. If the specific data cannot be directly cast or parsed into a `string` primitive, consider defining the mechanism in the getter and setter. More details can be found in the [C# Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/using-properties)
- ***If you choose to create properties, make sure all properties have the `JsonIgnore` and `NotMapped` properties***, this ensures that there is no duplication in storage and object output.

d

# Adding Investment Modules

```csharp
//======================
//StockInvestment.cs
//=====================
public class StockInvestment : InvestmentBase {

	// Step 1. Add Relevant Data Properties
	[JsonIgnore, NotMapped]
	public decimal StockPrice {
		get => decimal.Parse(this.InvestmentData["stockPrice"]);
		set => this.InvestmentData["stockPrice"] = value.ToString();
	}

	/* ... */

	//2. Add nullable field for typed AnalysisDelegate
	[JsonIgnore, NotMapped]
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

## Extending an Existing Investment Type
