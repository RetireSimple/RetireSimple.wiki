
# Investment

Namespace: RetireSimple.Engine.Data.Base

```csharp
public abstract class Investment
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Investment](./retiresimple.engine.data.base.investment)

## Properties

### **InvestmentData**

This is the easiest way to store data while maintaining type safety.
 It's recommended to create getter/setter methods for properties you expect to exist in this map

```csharp
public Dictionary<string, string> InvestmentData { get; set; }
```

#### Property Value

[Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

### **AnalysisOptionsOverrides**

Overrides to pass to the analysis module when invoking analysis.
 Check the summary of the specified analysis module for the possible analysis keys it expects. It is also important to note that the analysis module may not use all of the keys you pass in.

```csharp
public Dictionary<string, string> AnalysisOptionsOverrides { get; set; }
```

#### Property Value

[Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

### **InvestmentId**

Primary Key of the Investment Table

```csharp
public int InvestmentId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **InvestmentName**

Name of the investment (e.g. "My 401k")

```csharp
public string InvestmentName { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)

### **InvestmentType**

Discriminator Field for the Investment Table to differentiate investment Types.
 Check the discriminator configuration in [InvestmentBaseConfiguration](./retiresimple.engine.data.base.investmentbaseconfiguration) for valid discriminator values.

```csharp
public string InvestmentType { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)

### **AnalysisType**

The type of analysis module to use when invoking analysis.

```csharp
public string AnalysisType { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)

### **Expenses**

List of expense objects associated with this investment.
 This is not passed during JSON Serialization and should be accessed through EF.

```csharp
public List<Expense> Expenses { get; set; }
```

#### Property Value

[List&lt;Expense&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **TransfersFrom**

List of transfers objects associated with this investment that pull value from the investment.
 This is not passed during JSON Serialization and should be accessed through EF.

```csharp
public List<InvestmentTransfer> TransfersFrom { get; set; }
```

#### Property Value

[List&lt;InvestmentTransfer&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **TransfersTo**

List of transfers objects associated with this investment that add value to the investment.
 This is not passed during JSON Serialization and should be accessed through EF.

```csharp
public List<InvestmentTransfer> TransfersTo { get; set; }
```

#### Property Value

[List&lt;InvestmentTransfer&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **LastUpdated**

Value of the last time the object was updated. Can be used with [InvestmentModel.LastUpdated](./retiresimple.engine.data.analysis.investmentmodel#lastupdated) to determine if analysis needs to be run again.

```csharp
public Nullable<DateTime> LastUpdated { get; set; }
```

#### Property Value

[Nullable&lt;DateTime&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)

### **InvestmentModel**

The created [Investment.InvestmentModel](./retiresimple.engine.data.base.investment#investmentmodel) for this investment based on the [AnalysisModule&lt;T&gt;](./retiresimple.engine.data.base.analysismodule-1) run. If analysis has not been run prevously, this will be null.

```csharp
public InvestmentModel InvestmentModel { get; set; }
```

#### Property Value

[InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)

### **PortfolioId**

The ID of the [Portfolio](./retiresimple.engine.data.user.portfolio) that contains this investment object.

```csharp
public int PortfolioId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

## Methods

### **InvokeAnalysis(Dictionary&lt;String, String&gt;)**

Stub for invoking an associated analysis module.
 There is a bunch of things you can do before actually invoking the delegate, such as applying overrides or other logic.

```csharp
public abstract InvestmentModel InvokeAnalysis(Dictionary<string, string> options)
```

#### Parameters

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)
A set of externally defined options that should be used as an override

#### Returns

[InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)
Specifc model generated by the analysis module

### **ResolveAnalysisDelegate()**

```csharp
public void ResolveAnalysisDelegate()
```

# InvestmentVehicle

Namespace: RetireSimple.Engine.Data.Base

```csharp
public abstract class InvestmentVehicle
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [InvestmentVehicle](./retiresimple.engine.data.base.investmentvehicle)

## Fields

### **DefaultInvestmentVehicleOptions**

```csharp
public static Dictionary<string, string> DefaultInvestmentVehicleOptions;
```

## Properties

### **AnalysisOptionsOverrides**

```csharp
public Dictionary<string, string> AnalysisOptionsOverrides { get; set; }
```

#### Property Value

[Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

### **PortfolioId**

```csharp
public int PortfolioId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **InvestmentVehicleId**

```csharp
public int InvestmentVehicleId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **InvestmentVehicleName**

```csharp
public string InvestmentVehicleName { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)

### **InvestmentVehicleType**

```csharp
public string InvestmentVehicleType { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)

### **Investments**

```csharp
public List<Investment> Investments { get; set; }
```

#### Property Value

[List&lt;Investment&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **InvestmentVehicleModelId**

```csharp
public Nullable<int> InvestmentVehicleModelId { get; set; }
```

#### Property Value

[Nullable&lt;Int32&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)

### **InvestmentVehicleModel**

```csharp
public VehicleModel InvestmentVehicleModel { get; set; }
```

#### Property Value

[VehicleModel](./retiresimple.engine.data.analysis.vehiclemodel)

### **InvestmentVehicleData**

```csharp
public Dictionary<string, string> InvestmentVehicleData { get; set; }
```

#### Property Value

[Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

### **CashHoldings**

```csharp
public decimal CashHoldings { get; set; }
```

#### Property Value

[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)

### **LastUpdated**

```csharp
public DateTime LastUpdated { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)

## Methods

### **GenerateAnalysis(Dictionary&lt;String, String&gt;)**

Abstract Declaration for the analysis of a vehicle. While a general
 portion of the code remains the same, some of the things such as
 applying taxes differ by the vehicle, so this is functionally a template method

```csharp
internal VehicleModel GenerateAnalysis(Dictionary<string, string> options)
```

#### Parameters

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[VehicleModel](./retiresimple.engine.data.analysis.vehiclemodel)

### **SimulateCashContributions(Dictionary&lt;String, String&gt;)**

```csharp
public abstract List<decimal> SimulateCashContributions(Dictionary<string, string> options)
```

#### Parameters

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **GeneratePreTaxModels(Dictionary&lt;String, String&gt;, List&lt;InvestmentModel&gt;, List&lt;Decimal&gt;)**

```csharp
public abstract InvestmentModel GeneratePreTaxModels(Dictionary<string, string> options, List<InvestmentModel> models, List<decimal> cashContribution)
```

#### Parameters

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

`models` [List&lt;InvestmentModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

`cashContribution` [List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

#### Returns

[InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)

### **GeneratePostTaxModels(Dictionary&lt;String, String&gt;, List&lt;InvestmentModel&gt;, List&lt;Decimal&gt;)**

```csharp
public abstract InvestmentModel GeneratePostTaxModels(Dictionary<string, string> options, List<InvestmentModel> models, List<decimal> cashContribution)
```

#### Parameters

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

`models` [List&lt;InvestmentModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

`cashContribution` [List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

#### Returns

[InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)

### **GetContainedInvestmentModels(Dictionary&lt;String, String&gt;)**

```csharp
internal List<InvestmentModel> GetContainedInvestmentModels(Dictionary<string, string> options)
```

#### Parameters

`options` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[List&lt;InvestmentModel&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **MergeOverrideOptions(Dictionary&lt;String, String&gt;)**

```csharp
internal Dictionary<string, string> MergeOverrideOptions(Dictionary<string, string> manualOptions)
```

#### Parameters

`manualOptions` [Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

#### Returns

[Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)

# InvestmentModel

Namespace: RetireSimple.Engine.Data.Analysis

```csharp
public class InvestmentModel
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)

## Properties

### **InvestmentModelId**

Primary Key ID of the object.

```csharp
public int InvestmentModelId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **InvestmentId**

Foreign Key ID of the Investment that this model is for.

```csharp
public int InvestmentId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **Investment**

```csharp
public Investment Investment { get; set; }
```

#### Property Value

[Investment](./retiresimple.engine.data.base.investment)

### **MaxModelData**

```csharp
public List<decimal> MaxModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **MinModelData**

```csharp
public List<decimal> MinModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **AvgModelData**

```csharp
public List<decimal> AvgModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **LastUpdated**

```csharp
public DateTime LastUpdated { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)

## Constructors

### **InvestmentModel()**

```csharp
public InvestmentModel()
```

## Methods

### **Variance()**

```csharp
public static decimal Variance()
```

#### Returns

[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)

# VehicleModel

Namespace: RetireSimple.Engine.Data.Analysis

```csharp
public class VehicleModel
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [VehicleModel](./retiresimple.engine.data.analysis.vehiclemodel)

## Properties

### **ModelId**

```csharp
public int ModelId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **InvestmentVehicleId**

```csharp
public int InvestmentVehicleId { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

### **LastUpdated**

```csharp
public DateTime LastUpdated { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)

### **MaxModelData**

```csharp
public List<decimal> MaxModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **MinModelData**

```csharp
public List<decimal> MinModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **AvgModelData**

```csharp
public List<decimal> AvgModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **TaxDeductedMaxModelData**

```csharp
public List<decimal> TaxDeductedMaxModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **TaxDeductedMinModelData**

```csharp
public List<decimal> TaxDeductedMinModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

### **TaxDeductedAvgModelData**

```csharp
public List<decimal> TaxDeductedAvgModelData { get; set; }
```

#### Property Value

[List&lt;Decimal&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)

## Constructors

### **VehicleModel()**

Parameterless Constructor for EF, DO NOT REMOVE

```csharp
public VehicleModel()
```

### **VehicleModel(Int32, InvestmentModel, InvestmentModel)**

```csharp
public VehicleModel(int vehicleId, InvestmentModel preTaxModel, InvestmentModel postTaxModel)
```

#### Parameters

`vehicleId` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)

`preTaxModel` [InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)

`postTaxModel` [InvestmentModel](./retiresimple.engine.data.analysis.investmentmodel)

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
