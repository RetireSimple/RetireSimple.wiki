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

>NOTE - In its current implementation, `ResolveAnalysisDelegate` is not very polymorphic given that it effectively changes the delegate based on a string and not a type. This is a limitation of the current implementation and may be changed in the future with Reflection, but this is a low priority.

- `InvokeAnalysis` is an abstract stub that is used to invoke the analysis delegate stored in a subclass.

## Adding Investment Modules

Below are some common steps to adding a new investment module:

- For any information that would bee needed to analyze an investment, create a C# property with the getter and setter retreiving/storing information in the `InvestmentData` dictionary. This ensures that the information is serialized/deserialized properly in the database.
-

### Extending an Existing Investment Type

TODO

### Adding a new Investment Type

TODO

# Analysis Modules

In essence, analysis modules are methods that have an investment module type as a parameter and return an `InvestmentModel` object. This allows for a great deal of flexibility in allowing for new analysis methods to be implemented for specific investment types. Investment Modules will define a delegate type so that analysis modules matching the delegate signature can be used for that investment type.

For a certain analysis module to work with a certain investment type, it must match the specific `AnalysisDelegate` signature for that investment class. Given how inheritance works in C#, it also means that yu

## Some Caveats

## Adding Analysis Modules

Analysis modules are fundamentally

### Adding New Analysis for Existing Investment Types

TODO

### Adding New Analysis for New Investment Types

TODO

### Adding New Analysis Using Existing Analysis Modules (Layering)

Depending on the analysis, it may be desired to use results from an existing analysis module and apply some "transformation" to the data to achieve the result. For example, a new module for stock analysis that uses a Monte Carlo Simulation but applies inflation to the results could first run the simulation, then modify the resulting values to account for inflation. Such an example can be seen in the `StockAS` class where this is implemented:

```csharp
public static InvestmentModel InflationAdjustedMonteCarlo(StockInvestment investment, Dictionary<string,string> options)


```

# Investment Vehicle Modules

TODO

## Investment Vehcile Analysis

A core difference between investments and investment vehicles in regards to analysis is that each type of investment vehicle must define their own analysis rules.
TODO - Update this may change???

## Adding Investment Vehicle Modules




# Visualization Modules

NOTE this will not be documented until the frontend has been more elaborated upon
