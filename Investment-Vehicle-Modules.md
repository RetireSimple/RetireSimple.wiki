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
