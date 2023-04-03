# InvestmentApi

Namespace: RetireSimple.Engine.Api

```csharp
public class InvestmentApi
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [InvestmentApi](./retiresimple.engine.api.investmentapi)

## Constructors

### **InvestmentApi(EngineDbContext)**

```csharp
public InvestmentApi(EngineDbContext context)
```

#### Parameters

`context` [EngineDbContext](./retiresimple.engine.data.enginedbcontext)

## Methods

### **GetAllInvestments()**

Gets a list of all [Investment](./retiresimple.engine.data.base.investment) objects

```csharp
public List<Investment> GetAllInvestments()
```

#### Returns

[List&lt;Investment&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **GetSingularInvestments()**

Gets a list of all [Investment](./retiresimple.engine.data.base.investment) objects that are not associated with an [InvestmentVehicle](./retiresimple.engine.data.base.investmentvehicle).

```csharp
public List<Investment> GetSingularInvestments()
```

#### Returns

[List&lt;Investment&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **GetInvestment(Int32)**

Gets a single investment by its id. Returns null if no investment with the specified id exists.

```csharp
public Investment GetInvestment(int id)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

#### Returns

[Investment](./retiresimple.engine.data.base.investment)
The investment

### **Add(String, Dictionary&lt;String, String&gt;)**

Adds a new investment of the specified type, with investment-specific parameters set to the respective keys in . The analysis used can also be set by adding the key-value pair `["AnalysisType"] = [analysisNameString]` in `parameters`. If `parameters` does not contain a key for an investment-specific parameter or for the type of analysis to use, the default value defined by the investment for that parameter is used. If `parameters` is empty or null, the analysis used and other investment-specific parameters will be set to their default values.

```csharp
public int Add(string type, Dictionary<string, string> parameters)
```

#### Parameters

`type` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)

`parameters` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)
If unused, automatically uses internal defaults for creating the investment

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)
ID of the newly created investment after it is saved in the database

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)
The specified investment type was not found

### **Remove(Int32)**

Removes the investment with the specified ID. If the specified investment has any
 [InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel) or [Expense](./retiresimple.engine.data.base.expense)a
 associated with it, those are deleted as well. However, if there are any
 [InvestmentTransfer](./retiresimple.engine.data.expense.investmenttransfer) objects related to this investment in any form, an
 [InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception) is thrown.

```csharp
public void Remove(int id)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)
If the specified investment does not exist

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)
If the remove occurs while the investment still has
            some  objects related to it.

### **Update(Int32, Dictionary&lt;String, String&gt;)**

Updates many parameters in a specific investment based on the values defined in
 For simplicity, this method does not validate if the specified investment has such a parameter,
 rather it is inserted/overwritten directly to the internal [Investment.InvestmentData](./retiresimple.engine.data.base.investment#investmentdata)
 Values cannot be null, and keys will not be removable from this dictionary.

```csharp
public void Update(int id, Dictionary<string, string> parameters)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`parameters` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)
If the specified investment does not exist

### **UpdateAnalysisOptions(Int32, Dictionary&lt;String, String&gt;)**

Updates the [Investment.AnalysisOptionsOverrides](./retiresimple.engine.data.base.investment#analysisoptionsoverrides) with the
 specified analysis option and option value. No actual validation of the value with
 respect to the analysis option is performed in this method.
 If a key exists in  and also exists in the current overrides,
 the value is overwritten. If a key in
 has its value as an empty string, the key is removed from the overrides if the key exists.
 If a key in  does not exist in the current overrides, it is added.

```csharp
public void UpdateAnalysisOptions(int id, Dictionary<string, string> options)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

### **GetAnalysis(Int32, Dictionary&lt;String, String&gt;)**

Returns a model of the investment based on that investment's chosen analysis and (optionally)
 any parameters that should be used as an override. If an existing [InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)
 already exists and the investment's last change is before the time the model was generated, no analysis
 is executed and the existing model is returned. If  is passed with a non-null
 value, the analysis is re-executed regardless if the model is up-to-date.

```csharp
public InvestmentModel GetAnalysis(int id, Dictionary<string, string> options)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)

### **GetAllAnalysis()**

```csharp
public Dictionary<string, InvestmentModel> GetAllAnalysis()
```

#### Returns

[Dictionary&lt;String, InvestmentModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

# InvestmentVehicleApi

Namespace: RetireSimple.Engine.Api

Defines common operations that may be perfomed on an investment vehicle.
 Requires passing an [EngineDbContext](./retiresimple.engine.data.enginedbcontext) instance on construction to use

```csharp
public class InvestmentVehicleApi
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [InvestmentVehicleApi](./retiresimple.engine.api.investmentvehicleapi)

## Constructors

### **InvestmentVehicleApi(EngineDbContext)**

```csharp
public InvestmentVehicleApi(EngineDbContext context)
```

#### Parameters

`context` [EngineDbContext](./retiresimple.engine.data.enginedbcontext)

## Methods

### **GetInvestmentVehicles()**

Returns all investment vehicle objects currently tracked by EF.

```csharp
public List<InvestmentVehicle> GetInvestmentVehicles()
```

#### Returns

[List&lt;InvestmentVehicle&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **GetInvestmentVehicle(Int32)**

Gest a specific investment vehicle by its ID. This is useful
 for retreiving a specific vehicle after it goes through multiple updates

```csharp
public InvestmentVehicle GetInvestmentVehicle(int vehicleId)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

#### Returns

[InvestmentVehicle](./retiresimple.engine.data.base.investmentvehicle)

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)
If no investment vehicle with the specified ID exists

### **GetAllVehicleInvestments()**

Returns a dictionary showing which investments are contained in a vehicle. Does not
 include individual investments. Keys of the dictionary are the IDs of the vehicles,

```csharp
public Dictionary<int, List<Investment>> GetAllVehicleInvestments()
```

#### Returns

[Dictionary&lt;Int32, List&lt;Investment&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

### **GetVehicleInvestments(Int32)**

Returns all the investments associated with a vehicle. Best used for getting the vehicle after
 updating it. Throws an [ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception) if the vehicle does not exist.

```csharp
public List<Investment> GetVehicleInvestments(int vehicleId)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

#### Returns

[List&lt;Investment&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **Add(String, Dictionary&lt;String, String&gt;)**

Creates a new InvestmentVehicle. During the creation process,
 a [CashInvestment](./retiresimple.engine.data.investment.cashinvestment) is created and bound to the internal
 relationship fields.

```csharp
public int Add(string type, Dictionary<string, string> options)
```

#### Parameters

`type` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **AddInvestmentToVehicle(Int32, Int32)**

Adds an investment to the vehicle. The investment must exist in the database
 before this operation, otherwise an [ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception) is thrown.

```csharp
public void AddInvestmentToVehicle(int vehicleId, int investmentId)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)
ID of the InvestmentVehicle object

`investmentId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)
ID of the Investment object

### **RemoveInvestmentFromVehicle(Int32, Int32)**

Removes an investment from an investment vehicle, then deletes the investment.

```csharp
public void RemoveInvestmentFromVehicle(int vehicleId, int investmentId)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`investmentId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)
If the investment or investment vehicle does not exist, or if the investment is not found in the investment vehicle

### **Remove(Int32)**

Removes an Investment Vehicle, along with all associated investments, models, and cash holdings.

```csharp
public void Remove(int vehicleId)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **Update(Int32, Dictionary&lt;String, String&gt;)**

Updates the name/cash holdings of the investment vehicle. Throws an [ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)
 if the vehicle does not exist. Ignores unkonwn fields present in .

```csharp
public void Update(int vehicleId, Dictionary<string, string> options)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)
A dictionary of options to update. Currently only "investmentVehicleName" and "cashHoldings" are supported.

### **UpdateAnalysisOverrides(Int32, Dictionary&lt;String, String&gt;)**

Updates the [InvestmentVehicle.AnalysisOptionsOverrides](./retiresimple.engine.data.base.investmentvehicle#analysisoptionsoverrides) with the
 specified analysis option and option value. No actual validation of the value with
 respect to the analysis option is performed in this method. If the value for a key
 is empty, it is removed from the dictionary if it exists.

```csharp
public void UpdateAnalysisOverrides(int vehicleId, Dictionary<string, string> options)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)
A dictionary of options to update.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)
If the vehicle could not be found

### **GetAnalysis(Int32, Dictionary&lt;String, String&gt;)**

Returns a model of the vehicle's value and based on the vehicle's defined analysis, set options, and (optionally)
 any parameters that should be used as an override. If an existing [VehicleModel](./retiresimple.engine.data.analysis.vehiclemodel)
 already exists and the investment's last change is before the time the model was generated, no analysis
 is executed and the existing model is returned. If  is passed with a non-null
 value, the analysis is re-executed regardless if the model is up-to-date.

```csharp
public VehicleModel GetAnalysis(int id, Dictionary<string, string> options)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[VehicleModel](./retiresimple.engine.data.analysis.vehiclemodel)

### **GetVehicleInvestmentModels(Int32, Dictionary&lt;String, String&gt;)**

```csharp
public List<InvestmentModel> GetVehicleInvestmentModels(int vehicleId, Dictionary<string, string> options)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[List&lt;InvestmentModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

# PortfolioApi

Namespace: RetireSimple.Engine.Api

```csharp
public class PortfolioApi
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PortfolioApi](./retiresimple.engine.api.portfolioapi)

## Constructors

### **PortfolioApi(EngineDbContext)**

```csharp
public PortfolioApi(EngineDbContext context)
```

#### Parameters

`context` [EngineDbContext](./retiresimple.engine.data.enginedbcontext)

## Methods

### **GetAnalysis(Int32, Dictionary&lt;String, String&gt;)**

```csharp
public PortfolioModel GetAnalysis(int id, Dictionary<string, string> options)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[PortfolioModel](./retiresimple.engine.data.analysis.portfoliomodel)

### **GetPortfolio(Int32)**

```csharp
public Portfolio GetPortfolio(int id)
```

#### Parameters

`id` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

#### Returns

[Portfolio](./retiresimple.engine.data.user.portfolio)

# EngineDbContext

Namespace: RetireSimple.Engine.Data

```csharp
public class EngineDbContext : DbContext
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DbContext → [EngineDbContext](#enginedbcontext)

## Properties

### **Investment**

```csharp
public DbSet<Investment> Investment { get; set; }
```

#### Property Value

DbSet&lt;Investment&gt;

### **InvestmentVehicle**

```csharp
public DbSet<InvestmentVehicle> InvestmentVehicle { get; set; }
```

#### Property Value

DbSet&lt;InvestmentVehicle&gt;

### **InvestmentModel**

```csharp
public DbSet<InvestmentModel> InvestmentModel { get; set; }
```

#### Property Value

DbSet&lt;InvestmentModel&gt;

### **Profile**

```csharp
public DbSet<Profile> Profile { get; set; }
```

#### Property Value

DbSet&lt;Profile&gt;

### **Portfolio**

```csharp
public DbSet<Portfolio> Portfolio { get; set; }
```

#### Property Value

DbSet&lt;Portfolio&gt;

### **Expense**

```csharp
public DbSet<Expense> Expense { get; set; }
```

#### Property Value

DbSet&lt;Expense&gt;

### **InvestmentTransfer**

```csharp
public DbSet<InvestmentTransfer> InvestmentTransfer { get; set; }
```

#### Property Value

DbSet&lt;InvestmentTransfer&gt;

### **InvestmentVehicleModel**

```csharp
public DbSet<VehicleModel> InvestmentVehicleModel { get; set; }
```

#### Property Value

DbSet&lt;VehicleModel&gt;

### **PortfolioModel**

```csharp
public DbSet<PortfolioModel> PortfolioModel { get; set; }
```

#### Property Value

DbSet&lt;PortfolioModel&gt;

### **Database**

```csharp
public DatabaseFacade Database { get; }
```

#### Property Value

DatabaseFacade

### **ChangeTracker**

```csharp
public ChangeTracker ChangeTracker { get; }
```

#### Property Value

ChangeTracker

### **Model**

```csharp
public IModel Model { get; }
```

#### Property Value

IModel

### **ContextId**

```csharp
public DbContextId ContextId { get; }
```

#### Property Value

DbContextId

## Constructors

### **EngineDbContext(DbContextOptions)**

```csharp
public EngineDbContext(DbContextOptions options)
```

#### Parameters

`options` DbContextOptions

## Methods

### **OnModelCreating(ModelBuilder)**

```csharp
protected void OnModelCreating(ModelBuilder modelBuilder)
```

#### Parameters

`modelBuilder` ModelBuilder
