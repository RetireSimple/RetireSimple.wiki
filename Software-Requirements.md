# Needs

1.  Current retirement planners are closed-source software
2.  Distrust issue of existing proprietary tools
3.  Current tools do not utilize user investment portfolio details
4.  Current tools do not consider future contributions and investments
5.  Current tools control details and control assumptions made by the system
6.  Software follows financial regulation/privacy laws
7.  Current tools do not allow users to explicitly include investment portfolio details
8.  Current tools do not allow users to specify details and find out about their investments


# Features
(Format (N1) indicating a link to Need 1.) 

1.  System has the option to track current and future balances (N4, N5)
2.  System represents balances in current and future dollars (N4, N8)
3.  System provides predictive models with a reasonable accuracy metric accounting for analysis variance. (N2, N8)
4.  System predictive models are accurate when there is no variability or estimates (N2, N8)
5.  System models list all assumptions (N2, N5, N8)
6.  System tracks data of financial assets related to retirement (N3)
7.  System integrates user-defined parameters in calculations (N3, N7)
8.  System has the option to specify annual contributions to Roth IRA/401k/403b/457 (N4, N5, N7)
9.  System allows the user to add an investment type (N3, N5, N7)
10.  System provides a rudimentary UI and results in presentation modules (N8)
11.  System can replace the results presentation module (N1, N8)
12.  System has an expandable analysis engine (N1)
13.  System has open-source code (N1, N2)
14.  Users can read about the software framework core (N1, N2)
15.  Programmers can request to make changes to the core framework (N1)
16.  MIT-licensed open-source repository (N6)


# Software Requirements
(Format (F1) indicating a link to Feature 1.)

## Architecture

* The software shall have separatable layers such that each layer could be deployed on separate machines/servers and still communicates as intended.
* At configuration time, the software shall allow for the use of different relational database management systems (RDBMS) to be used.
* At design time, the software framework shall allow for the simple addition of new types of investments
  * This extension can be on top of an existing investment type or by creating a completely new type
* At design time, the software framework shall allow for the simple addition of new types of investment vehicles
  * This extension can be on top of an existing investment vehicle type or by creating a completely new type
* At design time, the software framework shall allow for the simple addition of new types of analysis
  * This extension can be on top of an existing analysis type or by creating a completely new type.
* The software shall ensure that specific analyses are dependent on the type of investment and investment vehicle
* The software shall be designed to be used by a single user but could be modified to support multiple users
* The software shall be designed to be used by non-technical users but could be modified to support technical users
  * When adding a new type of investment or investment vehicle, the software shall not require an update to the database schema.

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
  * Analysis modules represent different types of analysis strategies.
    * Analysis modules must explicitly extend a subclass of the `AnalysisStrategy`. *They will be referred to as **Analysis Modules** for clarity*
      * To clarify the rule about extension: this is to ensure that the analysis is only used for the type of investment that it can be used for. This provides some semantic guarantees about the types of possible data we can apply the analysis to.
      * Analysis modules must be compatible with the investment module types they are designed to work with. For example, an analysis module that extends `StockAnalysisStrategy` must be compatible with `StockInvestment` and all modules that extend it.
      * Analysis modules do not have specific restrictions on what data they can store, but all data in the analysis module must be serializable to JSON.
* The framework will always guarantee a minimum base set of modules that cannot be removed to guarantee minimum system functionality. These modules are described in the [Base System Modules](#base-system-modules) section.
  * While these modules cannot be removed, they can be altered if desired at the risk of breaking dependent modules. This may make sense in some cases such as for modeling inv:estments in completely different markets.
* Multiple versions of the same module can be used by the framework at the same time, however versioning will not be done by an explicit field. Because the name of the module must be unique, including a version identifier in the module name is the mechanism by which this is possible.
* Adding/Removing/Updating modules cannot be done at runtime. This is to ensure that the system is not in an inconsistent state. The system must be recompiled and restarted to apply changes to the modules.
* Easily extensible and replaceable front-end framework containing user interface and presentation of analysis results
  * The framework will support replacing both the user interface and results presentation module. 
  * Front end communications with the backend are to be handled by backend Controllers and HTTP requests from the front-end.
  * Frontend considerations in regards to structure HERE

## Base System Modules

Analysis modules without inflation

* Common Investments: Stock, Fixed, Bond, Pension, Social Security
* Investment Vehicle: 401K, IRA, Roth IRA, RIRA, 401b, 457, after-tax investment account, pre-tax vehicles

Most users would know enough to tweak the particular investment types with parameters.
Solid core with the capability to add additional modules.
The analysis of that could also be simple to start but easy to replace over time.
Investment, analysis, and display modules are to be expandable. They are to be replaceable with modules that are more-complex without compromising the core system.

## Usability/User Interaction

### User Profiles

* The software shall allow for the creation of user profiles.
  * User profiles will contain relevant information related to that person such as age, expected retirement age, marriage status, risk tolerance, date-of-birth, etc.
  * User profiles will contain a list of portfolios that are associated with that user.
* The software shall allow for the modification of data in a user profile.
* The software shall allow for the deletion of a user profile.

### Portfolios

* The software shall allow users to create portfolios
  * Portfolios will contain a list of investments
  * Portfolios will contain a list of investment vehicles
  * Portfolios will contain a list of expenses
  * Portfolios will contain a list of transfers
  * Portfolios will contain a set of default analysis parameters
* The software shall allow users to modify details of a portfolio
* The software shall allow users to delete portfolios from their profile
* The software shall allow users to copy details from an existing portfolio (After creating a new portfolio the user shall be able to duplicate and adjust an existing portfolio)

### Investments

* The software shall allow users to add investments to portfolios
  * Investments must reference a specific investment module to determine the available data fields and type of analysis that can be performed on the investment.
* The software shall allow users to modify investments in portfolios
* The software shall allow users to delete investments in portfolios
* The software shall allow users to add investments to investment vehicles
* The software shall allow users to modify investments in investment vehicles
* The software shall allow users to delete investments in investment vehicles

### Investment Vehicles

* The software shall allow users to add investment vehicles to portfolios
  * Investment vehicles will contain a list of investments
  * The analysis for an investment vehicle will perform the analysis for each investment in the investment vehicle and aggregate the results, then apply tax calculations.
  * Investment vehicles will have an optional field that defines an amount that will be contributed to the vehicle each year.
    * Should this field have a value greater than zero, then fields that define a percentage of the contribution that gotes to a specific type of investment.
* The software shall allow users to modify investment vehicles in portfolios
* The software shall allow users to delete investment vehicles in portfolios

### Analysis

* The software shall be able to display transparent details of analysis to user
* The software shall enable user to define detailed parameter of an investment
* Analysis will be constrained to monthly intervals for values
* Analysis will account for a living expense that will deduct from the total value of the portfolio each month after the user's specified retirement age
* Investment/Investment Vehicle analysis will include expenses/transfers in the resulting model
  * This inclusion does not have to occur during the initial model simulation, but can be applied afterward.
* The software should be able to display transparent details of analysis to user
* The software should enable user to define detailed parameter of an investment
* The software should generate monthly analysis for user to view and modify
* The software shall allow for investments and investment vehicles to override the default profile options.

### Expenses

* The software shall allow the user to add expenses to a portfolio
  * Expenses can be set to apply once or to be recurring over a specific interval
  * Expenses can only deduct a fixed amount from the total value of the portfolio
  * Expenses must deduct from an investment or investment vehicle. If the expense is deducted from an investment vehicle, then the expense will be deducted from the total value of the investment vehicle.
* The software shall allow the user to modify expenses in a portfolio
* The software shall allow the user to delete expenses in a portfolio

### Transfers

* The software shall allow the user to create transfers between investments
  * The software shall require the investments that are modified by the transfer to exist in the system.
* The software shall allow the user to create transfers between investment vehicles
  * The software shall require the investment vehicles that are modified by the transfer to exist in the system.
* The software shall incorporate investment transfers in any resulting analysis.

## Security

* The software should encrypt all personal information related to the user
* The software should encrypt all financial information related to the user 
  * Similarly, this may not be worth encrypting all financial information as that’s pretty much everything being stored. If it’s a subset of the DB, identify the subset. 
* Logins?
  * Will there be logins of any kind? 
  * will one be able to access the information w/o a login and circumvent the encryption you’re specifying?
  * What personal information is stored and what is then encrypted? I would suggest only encrypting that information which is somewhat sensitive like date of birth and income (unless the whole DB is encrypted).


