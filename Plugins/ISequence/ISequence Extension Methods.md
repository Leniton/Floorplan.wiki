A few useful extension methods for [ISequence interface](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface) implementations

### EndThen(Action)
Adds a callback for when the sequence finishes and ends the sequence
```csharp
public void Method(this ISequence sequence, Action onEnd)
```
#### Parameters
##### sequence

> [ISequence](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

The sequence being finished
##### onEnd

> [Action](https://learn.microsoft.com/en-us/dotnet/api/system.action)

Callback for when the sequence finishes
#### Remarks
[onEnd](https://github.com/Leniton/Floorplan/wiki/ISequence-Extension-Methods#onEnd) will only be called once. if the same sequence begins again the callback will not be called
### BeginChained()
Begins a sequence and returns the sequence, so you can chain methods
```csharp
public T BeginChained<T>(this T sequence) where T : ISequence
```
#### Parameters
##### sequence

> T of type [ISequence](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

The sequence being started
#### Returns
The sequence after its [Begin()](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#Begin) has been called
### AddFinishedCallback(Action)
Adds a callback to the sequence's [OnFinished](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#OnFinished) and returns the sequence, so you can chain methods
```csharp
public static T AddFinishedCallback<T>(this T sequence, Action callback) where T : ISequence
```
#### Parameters
##### sequence

> T of type [ISequence](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface)

The sequence the callback will be added to
##### callback

> [Action](https://learn.microsoft.com/en-us/dotnet/api/system.action)

Callback being added to the sequence's [OnFinished](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#OnFinished)
#### Returns
The sequence after the callback has been added