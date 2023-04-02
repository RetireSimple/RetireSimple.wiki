Investment vehicle modules are designed to represent investment accounts such as IRAs or 401ks. Effectively, they are simply a collection of investments, with a template method used for generating two different types of analysis: a pure "aggregate" of vehicle investments, and that aggregate but after applying tax rules. There are limits to how you implement vehicles but this is primarily to ensure a consistent analysis flow.

# Contents of an Investment Vehicle Module

Similar to how [Investment Modules](Investment-Modules) are implemented, all investment vehicles extend the `InvestmentVehicle` class (in the `RetireSimple.Engine.Data` namespace), providing a similar concept of a common backbone but for investment vehicles. This does mean that like investment modules, ***there are some important aspects of investment modules that are mandated as a design contract to enforce semantic guarantees of the framework.***

All investment modules are expected to have the following:

- They are a class that extend the `RetireSimple.Engine.Data.Base.InvestmentVehicle` abstract class
  - Because of this, they must implement the abstract methods `SimulateCashContributions`, `GeneratePreTaxModels`, and `GeneratePostTaxModels`. These are used in the template method that returns the analysis data for the vehicle as a whole.
- The class must have an `InvestmentVehicleModule` attribute associated with it.
  - ***The attribute serves as metadata to identify the class as an investment vehicle module, which is used by Entity Framework when it configures data mapping between the derived types of `Base.Investment`***

## Storing Investment Vehicle Data

Investment vehicles don't necessarily hold related to the *properties* of the vehicle, but rather how it should be analyzed. While the property approach used in [investment modules](Investment-Modules#contents-of-an-investment-module) will also work with investment vehicles (using the `InvestmentVehicleData` dictionary), we also suggest determining if the data is related to configuring analysis. If that is the case, store the data directly in the `AnalysisOptionsOverrides` dictionary.

## How Investment Vehicle Analysis Works

The decision to use a template method for analyzing vehicles comes from the fact that most vehicle analysis is based on a generalized set of steps, each which may vary based on the type of vehicle. The template itself is the `GetAnalysis(OptionsDict)` method in `Base.InvestmentVehicle`, and the general set of steps can be seen below:

```csharp
public VehicleModel GenerateAnalysis(OptionsDict options) {
	var combinedOptions = MergeOverrideOptions(options);
	var containedModels = GetContainedInvestmentModels(combinedOptions);

	//Abstract Methods overridden in concrete vehicles
	var cashSim = SimulateCashContributions(combinedOptions);
	var preTaxModel = GeneratePreTaxModels(combinedOptions, containedModels, cashSim);
	var postTaxModel = GeneratePostTaxModels(combinedOptions, containedModels, cashSim);

	//Return a constructed model
	var newModel =	new VehicleModel(InvestmentVehicleId, preTaxModel, postTaxModel);
	return newModel;
}
```

As shown, there are three abstract methods that power this template:

- `SimulateCashContributions` serves as the mechanism to determine how much cumulative money is contributed to a vehicle over time. This allows for logic such as employer matches to be properly accounted for without duplicated logic regardless of the model.
- `GeneratePreTaxModels` takes in the cash contributions, all of the investment models for investment in the vehicles, and aggregates the values without applying tax rules.
- `GeneratePostTaxModels` uses the same inputs as `GeneratePreTaxModels`, but also applies tax impact analysis. The effective way to understand the difference is that this assumes that things such as capital gains in the vehicle become immediately realized, rather than upon withdrawal.

It should be noted that some inputs may be subject to change to accommodate for more advanced analysis features such as expenses and mandated distributions.

Since most vehicles share common behavior, we provide some static methods that can be used in the `Analysis.VehicleDefaultAS` that can be used in the implementation of the module's abstract methods.

# Adding Investment Vehicle Modules

Similar to [investment modules](Investment-Modules#adding-investment-modules), there are a common set of steps that can be applied to creating an investment module:

1. Create a class that extends `Base.InvestmentVehicle`
2. Give that class the `InvestmentVehicleModule` attribute
3. *(Optional)* Add properties in a similar manner to that of investment modules
4. Implement the `SimulateCashContributions()`, `GeneratePreTaxModels()`, and `GeneratePostTaxModels()` abstract methods. This implementation may simply just call and return the result of a default methodology implemented in the Analysis.D

This means that some vehicle modules can have a very simple implementation, such as the one for an IRA:

```csharp
[InvestmentVehicleModule]
public class VehicleIRA : Base.InvestmentVehicle {
	public override InvestmentModel GeneratePostTaxModels
	(OptionsDict options, List<InvestmentModel> models, List<decimal>? cashContribution = null)
		=> VehicleDefaultAS.GeneratePreTaxModelDefault(options, models, cashContribution);

	public override InvestmentModel GeneratePreTaxModels
	(OptionsDict options, List<InvestmentModel> models, List<decimal>? cashContribution = null)
		=> VehicleDefaultAS.GeneratePostTaxModelDefault(options, models, cashContribution);

	public override List<decimal> SimulateCashContributions
	(OptionsDict options)
		=> VehicleDefaultAS.SimulateCashContributionsDefault(this, options);
}
```

## Extending Investment Vehicle Modules

Again, similar to the same principles as those mentioned in [investment modules](Investment-Modules#extending-investment-modules), ***we do not suggest extending existing investment modules as we do not have testing in place to verify the behavior of such an inheritance model***. The section in the investment module documentation can be used to understand more specifics and provides an alternative solution.
