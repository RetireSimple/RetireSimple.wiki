
***NOTE: As of v1.2 of the engine, there are optimizations to how investment modules are implemented. If you choose to work with a "legacy" version of this software, [see here for the legacy version of this documentation](Investment-Modules-Legacy-Implementation)***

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
  - ***The attribute serves as metadata to identify the class as an investment module, which is used by Entity Framework when it configures data mapping between the derived types of `Base.Investment`***
  - ***The argument to the attribute helps determine where to "mount" the analysis module at runtime***
  - i.e., The implementation of `StockInvestment` would set the analysis module to the `AnalysisMethod` property, so the attribute attached to the `StockInvestment` class would look like `[InvestmentModule(nameof(AnalysisMethod))]`
  - The use of the C# `nameof()` operator is recommended for resiliency.
- The module class must have a constructor that takes a string as a parameter, which calls the base constructor using that same parameter.
  - ***The string parameter is used by the API and Entity Framework to know which analysis module to attach when constructing the investment module***
  - i.e., the `StockInvestment` class has a constructor that looks like `public StockInvestment(string analysisType): base(analysisType){}`
- The module class must have a overloaded constructor that takes in an `OptionsDict`. It is still required to call the `base` constructor but can use the value associated with the `"analysisType"` key in that dictionary.
  - ***This constructor is used by `InvestmentApi` to create investments from Dictionary/JSON inputs. This gives more flexibility on how you initialize the investment (i.e. conditionally populating inputs)***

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

# Adding Investment Modules

Overall, creating an investment module is a very simple set of steps:

1. Create a class that extends `RetireSimple.Engine.Data.Base.Investment`
2. Give the class the `InvestmentModule` Attribute
3. Create a nullable public property of type `AnalysisModule<T>`, where T is the same type as the class. Put the name of that property as an argument into the `InvestmentModule` attribute
   1. It is also important to give that field the `JsonIgnore` and `NotMapped` attributes to prevent .NET from trying to serialize a method without knowing how to!
4. Add as many properties that store/retrieve data from `InvestmentData` as needed to represent specific investment data
5. Give the class a constructor requiring a `string` input and have it extend the `Base.Investment` constructor with a string argument
6. Give the class another constructor that takes in an `OptionsDict`, which is used by the `InvestmentApi` to populate fields based on a list of fields.
   - Because this is still a derived class, the constructor should still call the `base` string constructor, but you can pass in the value associated with the `analysisType` key, which is expected by the API.
7. Implement the `InvokeAnalysis()` method. This usually doesn't require additional logic and the implementation in the example is a general good start.

Below is an abbreviated example of how we implemented a module representing stocks. Comments are used where clear to indicate which step that code is added:

```csharp
//======================
//StockInvestment.cs
//=====================

[InvestmentModule(nameof(AnalysisMethod))]
public class StockInvestment : Base.Investment {

	//Step 4 - Add properties that work against InvestmentData
	[JsonIgnore, NotMapped]
	public decimal StockPrice {
		get => decimal.Parse(InvestmentData["stockPrice"]);
		set => InvestmentData["stockPrice"] = value.ToString();
	}

	[JsonIgnore, NotMapped]
	public string StockTicker {
		get => InvestmentData["stockTicker"];
		set => InvestmentData["stockTicker"] = value;
	}

	//More fields can follow, this is just for example purposes...

	//Step 3: Create the property
	[JsonIgnore, NotMapped]
	public AnalysisModule<StockInvestment>? AnalysisMethod { get; set; }

	//Step 5: Create an constructor taking a string, have it extend
	//Investment.Base(string)
	public StockInvestment(string analysisType) : base(analysisType) { }

	//Step 6: Create a constructor taking an OptionsDict for use by InvestmentApi
	public StockInvestment(OptionsDict params)
		: base(params["analysisType"]){
			StockPrice = decimal.Parse(params.GetValueOrDefault(params["stockPrice"], "0"));
			//And so on...
	}

	//Step 7: Implement the InvokeAnalysis method
	public override InvestmentModel InvokeAnalysis(OptionsDict options) =>
		AnalysisMethod is not null
		? AnalysisMethod(this, options)
		: throw new InvalidOperationException("The specified investment has no specified analysis");
}
```

## Extending Investment Modules

Originally, the notion of creating "abstract" or simply extending an existing investment module was supported given the original design. However ***this practice is now discouraged as there is no easy testing process to ensure that the mechanisms used by Analysis Modules support such a practice***. This recommendation may change if there is testing or changes to support this type of design, but from a resilience standpoint the current stance is to not support this practice directly.

The current recommendation is to simply create a new module that would contain the base and extended properties of the investment, and clone analysis modules for use with the extended type as needed. While this does increase code duplication, it is easier to determine if a misconfiguration error occurred by isolating faults to a single level of the `Base.Investment` inheritance tree.
