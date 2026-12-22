# ExecutionUsageCost

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CacheWriteCostPerUnitInEuro** | Pointer to **float64** | Euro per unit for cache-write input tokens, on input-tokens-per-million templates only. When unset, those tokens bill at cost_per_unit_in_euro. Set on cost item templates only and always empty on cost items, whose cost_per_unit_in_euro holds the rate billed. | [optional] 
**CachedInputCostPerUnitInEuro** | Pointer to **float64** | Euro per unit for cached input tokens, on input-tokens-per-million templates only. When unset, those tokens bill at cost_per_unit_in_euro. Set on cost item templates only and always empty on cost items, whose cost_per_unit_in_euro holds the rate billed. | [optional] 
**CostPerUnitInEuro** | Pointer to **float64** |  | [optional] 
**CostUnit** | Pointer to [**AIModelCostUnit**](AIModelCostUnit.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**LongContextCostPerUnitInEuro** | Pointer to **float64** |  | [optional] 
**ResultingCostInEuro** | Pointer to **float64** |  | [optional] 
**UsedUnits** | Pointer to **float64** |  | [optional] 

## Methods

### NewExecutionUsageCost

`func NewExecutionUsageCost() *ExecutionUsageCost`

NewExecutionUsageCost instantiates a new ExecutionUsageCost object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExecutionUsageCostWithDefaults

`func NewExecutionUsageCostWithDefaults() *ExecutionUsageCost`

NewExecutionUsageCostWithDefaults instantiates a new ExecutionUsageCost object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCacheWriteCostPerUnitInEuro

`func (o *ExecutionUsageCost) GetCacheWriteCostPerUnitInEuro() float64`

GetCacheWriteCostPerUnitInEuro returns the CacheWriteCostPerUnitInEuro field if non-nil, zero value otherwise.

### GetCacheWriteCostPerUnitInEuroOk

`func (o *ExecutionUsageCost) GetCacheWriteCostPerUnitInEuroOk() (*float64, bool)`

GetCacheWriteCostPerUnitInEuroOk returns a tuple with the CacheWriteCostPerUnitInEuro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCacheWriteCostPerUnitInEuro

`func (o *ExecutionUsageCost) SetCacheWriteCostPerUnitInEuro(v float64)`

SetCacheWriteCostPerUnitInEuro sets CacheWriteCostPerUnitInEuro field to given value.

### HasCacheWriteCostPerUnitInEuro

`func (o *ExecutionUsageCost) HasCacheWriteCostPerUnitInEuro() bool`

HasCacheWriteCostPerUnitInEuro returns a boolean if a field has been set.

### GetCachedInputCostPerUnitInEuro

`func (o *ExecutionUsageCost) GetCachedInputCostPerUnitInEuro() float64`

GetCachedInputCostPerUnitInEuro returns the CachedInputCostPerUnitInEuro field if non-nil, zero value otherwise.

### GetCachedInputCostPerUnitInEuroOk

`func (o *ExecutionUsageCost) GetCachedInputCostPerUnitInEuroOk() (*float64, bool)`

GetCachedInputCostPerUnitInEuroOk returns a tuple with the CachedInputCostPerUnitInEuro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedInputCostPerUnitInEuro

`func (o *ExecutionUsageCost) SetCachedInputCostPerUnitInEuro(v float64)`

SetCachedInputCostPerUnitInEuro sets CachedInputCostPerUnitInEuro field to given value.

### HasCachedInputCostPerUnitInEuro

`func (o *ExecutionUsageCost) HasCachedInputCostPerUnitInEuro() bool`

HasCachedInputCostPerUnitInEuro returns a boolean if a field has been set.

### GetCostPerUnitInEuro

`func (o *ExecutionUsageCost) GetCostPerUnitInEuro() float64`

GetCostPerUnitInEuro returns the CostPerUnitInEuro field if non-nil, zero value otherwise.

### GetCostPerUnitInEuroOk

`func (o *ExecutionUsageCost) GetCostPerUnitInEuroOk() (*float64, bool)`

GetCostPerUnitInEuroOk returns a tuple with the CostPerUnitInEuro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostPerUnitInEuro

`func (o *ExecutionUsageCost) SetCostPerUnitInEuro(v float64)`

SetCostPerUnitInEuro sets CostPerUnitInEuro field to given value.

### HasCostPerUnitInEuro

`func (o *ExecutionUsageCost) HasCostPerUnitInEuro() bool`

HasCostPerUnitInEuro returns a boolean if a field has been set.

### GetCostUnit

`func (o *ExecutionUsageCost) GetCostUnit() AIModelCostUnit`

GetCostUnit returns the CostUnit field if non-nil, zero value otherwise.

### GetCostUnitOk

`func (o *ExecutionUsageCost) GetCostUnitOk() (*AIModelCostUnit, bool)`

GetCostUnitOk returns a tuple with the CostUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostUnit

`func (o *ExecutionUsageCost) SetCostUnit(v AIModelCostUnit)`

SetCostUnit sets CostUnit field to given value.

### HasCostUnit

`func (o *ExecutionUsageCost) HasCostUnit() bool`

HasCostUnit returns a boolean if a field has been set.

### GetDescription

`func (o *ExecutionUsageCost) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ExecutionUsageCost) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ExecutionUsageCost) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ExecutionUsageCost) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetLongContextCostPerUnitInEuro

`func (o *ExecutionUsageCost) GetLongContextCostPerUnitInEuro() float64`

GetLongContextCostPerUnitInEuro returns the LongContextCostPerUnitInEuro field if non-nil, zero value otherwise.

### GetLongContextCostPerUnitInEuroOk

`func (o *ExecutionUsageCost) GetLongContextCostPerUnitInEuroOk() (*float64, bool)`

GetLongContextCostPerUnitInEuroOk returns a tuple with the LongContextCostPerUnitInEuro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongContextCostPerUnitInEuro

`func (o *ExecutionUsageCost) SetLongContextCostPerUnitInEuro(v float64)`

SetLongContextCostPerUnitInEuro sets LongContextCostPerUnitInEuro field to given value.

### HasLongContextCostPerUnitInEuro

`func (o *ExecutionUsageCost) HasLongContextCostPerUnitInEuro() bool`

HasLongContextCostPerUnitInEuro returns a boolean if a field has been set.

### GetResultingCostInEuro

`func (o *ExecutionUsageCost) GetResultingCostInEuro() float64`

GetResultingCostInEuro returns the ResultingCostInEuro field if non-nil, zero value otherwise.

### GetResultingCostInEuroOk

`func (o *ExecutionUsageCost) GetResultingCostInEuroOk() (*float64, bool)`

GetResultingCostInEuroOk returns a tuple with the ResultingCostInEuro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResultingCostInEuro

`func (o *ExecutionUsageCost) SetResultingCostInEuro(v float64)`

SetResultingCostInEuro sets ResultingCostInEuro field to given value.

### HasResultingCostInEuro

`func (o *ExecutionUsageCost) HasResultingCostInEuro() bool`

HasResultingCostInEuro returns a boolean if a field has been set.

### GetUsedUnits

`func (o *ExecutionUsageCost) GetUsedUnits() float64`

GetUsedUnits returns the UsedUnits field if non-nil, zero value otherwise.

### GetUsedUnitsOk

`func (o *ExecutionUsageCost) GetUsedUnitsOk() (*float64, bool)`

GetUsedUnitsOk returns a tuple with the UsedUnits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedUnits

`func (o *ExecutionUsageCost) SetUsedUnits(v float64)`

SetUsedUnits sets UsedUnits field to given value.

### HasUsedUnits

`func (o *ExecutionUsageCost) HasUsedUnits() bool`

HasUsedUnits returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


