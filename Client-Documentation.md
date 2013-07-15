# Function Documentation

# Engine Events

---

## criticalError

|Parameter|Type|Description|
|--------:|:--:|:----------|
|errorId|`Number`| number that explains the type of the error |
|errorData|`Number`| number that explains the reason of the error |

The most important event for the client in the CW:T development phase. A client should only 
visualize the error numbers for the user. This enables us to prevent unnecessary error messages
and confusing messages in front of the user. The visualization of the error numbers is important
for bug reports.

---

## buildUnit

|Parameter|Type|Description|
|--------:|:--:|:----------|
|x|`Number`|`x` coordinate of the factory|
|y|`Number`|`y` coordinate of the factory|
|type|`String`|Name of the target unit type that will be created|

Build unit events will be invoked when a unit will be produced by a factory. This event will be fired before the `createUnit` and `markUnitNonActable`event.

---

## createUnit

|Parameter|Type|Description|
|--------:|:--:|:----------|
|pid|`Number`|id of the player which owns the created unit|
|x|`Number`|`x` coordinate of the factory|
|y|`Number`|`y` coordinate of the factory|
|type|`String`|Name of the target unit type that will be created|

xxxx

---

## markUnitNonActable

|Parameter|Type|Description|
|--------:|:--:|:----------|
|uid|`Number`| Id of the unit object |

Every time when a unit becomes unusable for the current active turn then the `markUnitNonActable` event will be invoked.

---

## markUnitActable

|Parameter|Type|Description|
|--------:|:--:|:----------|
|uid|`Number`| Id of the unit object |

Every time when a unit becomes usable for the current active turn then the `markUnitActable` event will be invoked.