Inherits the [ISequence interface](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

A sequence wrapper that runs a different sequence depending whether the given condition is true or false
# Table of Contents
## Events
| Name            | Description                             |
| --------------- | --------------------------------------- |
| [OnFinished](#OnFinished) | Callback for when the sequence finishes |
## Constructors

| Name                                                                                                         | Description                                                                            |
| ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| [BranchedSequence(ISequence,ISequence,Func\<Bool>)](<#BranchedSequence(ISequence,ISequence,Func%3CBool%3E)>) | Creates a sequence that runs one of two sequences, depending on the _condition_ output |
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
### BranchedSequence(ISequence,ISequence,Func\<Bool>)
Creates a sequence that runs either _main_ or _alt_ sequence, depending on the _condition_ output
```csharp
public BranchedSequence(ISequence main, ISequence alt, Func<bool> contidion)
```
#### Parameters
##### main

> [ISequence interface](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

The sequence that will run if the condition is true
##### alt

> [ISequence interface](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

The sequence that will run if the condition is false
##### sequenceCondition

> [Func\<bool>](https://learn.microsoft.com/en-us/dotnet/api/system.func-1?view=net-9.0)

The condition that determines which sequence to run
#### Remarks
If the _condition_ is null, the _main_ sequence will always run
## Methods
### Begin()
Checks the condition and begin one of the sequences based on the result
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
