# Needs

* Distrust issue of existing proprietary tools
* Current tools do not utilize all relevant factors
* Current tools cannot easily acquire data
* Current tools control details and control assumptions made by the system
* Software follows financial regulation/privacy laws

# Features

* System has the option to track current and future balances in current dollars
* System produces models that are transparent and lists assumptions
* System tracks data of financial assests related to retirement
* System integrates user-defined parameters in calculations
* System accounts for future user investment

# Software Requirements

## Programmability

* The framework should be designed to be easily extensible and programmable in modules.
* The framework will contain two types of modules: data modules and analysis modules.
  * Data modules represent different types of investments or investment vehicles.
    * Data modules that represent a type of investment must extend the `Investment` class or some subclass of it. *They will be referred to as **Investment Modules** for clarity*
      * It is recommended for investment modules that are similar to existing investment types to extend an existing subclass of `Investment` to avoid duplicating code or data.
      * If an investment module extends an existing investment module, it must be compatible with any analysis types that are compatible with the parent module. For example, an investment module that extends the `StockInvestments` module must be compatible with all implemented analysis modules supported by `StockInvestments` (in this example, the corresponding analysis modules must extend `StockAnalysisStrategy`).
      * Investment modules do not have specific restrictions on what data they can store, but all data in the investment module must be serializable to JSON.
    * Data modules that represent investment vehicles must extend the `InvestmentVehicle` class or some subclass of it. *They will be referred to as **Investment Vehicle Modules** for clarity*
      * The latter is recommended for investment vehicles that are similar to existing investment vehicles.
      * It should be noted that investment vehicle modules cannot be classified as investement modules, and vice versa. By design all classes extending `InvestmentVehicle` contains a list of `Investment` objects, and thus, an `Investment` object cannot be an `InvestmentVehicle` object.
      * Investment vehicle modules do not have specific restrictions on what data they can store, but all data in the investment vehicle module must be serializable to JSON **except** for the conatined `Investment` objects. This will be handled through a referential ID.
  * Analysis modules

* TODO- Base System Modules
* TODO- Usability/User Interaction
* TODO- Security/Architecture
