Inherits the [ISequence interface](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

A sequence wrapper that only runs the sequence if a certain condition is true, otherwise the sequence ends immediately
# Table of Contents
## Events
| Name                                                                                   | Description                             |
| -------------------------------------------------------------------------------------- | --------------------------------------- |
| [OnFinished](https://github.com/Leniton/Floorplan/wiki/Conditional-Sequence#OnFinished) | Callback for when the sequence finishes |
## Constructors

| Name | Description |
| ---- | ----------- |
|   [ConditionalSequence(Func\<Bool>,ISequence)](#conditionalsequencefuncboolisequence)   |      Creates a sequence that only runs if the condition is true       |
## Methods
| Name              | Description                                                                           |
| ----------------- | ------------------------------------------------------------------------------------- |
| [Begin()](#Begin) | Begins the sequence if the condition is true, otherwise the sequence ends immediately |
| [End()](#End)     | Requests the sequence to be finished                                                  |
# Content
## Events
### OnFinished
Callback when the sequence finishes
```csharp
public event Action OnFinished;
```
## Constructors
### ConditionalSequence(Func\<Bool>,ISequence)
Creates a sequence that only runs if the condition is true
```csharp
public ConditionalSequence(Func<bool> sequenceCondition, ISequence sequence)
```
#### Parameters
##### sequenceCondition

> [Func\<bool>](https://learn.microsoft.com/en-us/dotnet/api/system.func-1?view=net-9.0)

The condition needed for the sequence to run
##### sequence

> [ISequence interface](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

The sequence that will run if the condition is true
#### Remarks
If the _sequenceCondition_ is null, the sequence will always run
## Methods
### Begin()
Begins the sequence if the condition is true, otherwise the sequence ends immediately
```csharp
public void Begin()
```
### End()
Requests the sequence to be finished
```csharp
public void End()
```
# Examples
# See More
- [ISequence Interface](<ISequence Interface>)
- [Extension Methods](<ISequence Extension Methods>)
