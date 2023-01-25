TODO This page is under construction

# Investment Vehicle Modules

Investment vehicles modules are effectively a specialized type of investment module. We make this distinction however because allowing the `InvestmentBase` type to contain a list of itself can cause complications in the general model schema, and in reality such a list would not make sense. For example, a `StockInvestment` would not contain a list of other `StockInvestment` objects, nor would any `InvestmentVehicle` contain instances of itself.

## Investment Vehcile Analysis

A core difference between investments and investment vehicles in regards to analysis is that each type of investment vehicle must define their own analysis rules.
TODO - Update this may change???

## Adding Investment Vehicle Modules
