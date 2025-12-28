The ISequence interface is a simple structure for when you need a certain operation to [play out](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#Begin()), while being able to know [when it is done](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#OnFinished), and be able to [end it prematurely](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#End()) if necessary.
# Table of Contents
## Events
| Name            | Description                             |
| --------------- | --------------------------------------- |
| [[#OnFinished]] | Callback for when the sequence finishes |
## Methods
| Name         | Description                          |
| ------------ | ------------------------------------ |
| [[#Begin()]] | Begins the sequence                  |
| [[#End()]]   | Requests the sequence to be finished |
# Content
## Events
### OnFinished
Callback when the sequence finishes
```csharp
public event Action OnFinished;
```
## Methods
### Begin()
Begins the sequence
```csharp
public void Begin()
```
### End()
Requests the sequence to be finished
```csharp
public void End()
```
#### Observations
How long it takes for the sequence to be finished and call [[#OnFinished]] depends of the implementation; it can end immediately, or can take some more time. If you want to do something only after the sequence is finished, it is safer to wait for the [[#OnFinished]] callback before doing them
# Examples
```csharp

```
# See More