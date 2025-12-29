The ISequence interface is a simple structure for when you need a certain operation to [play out](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#Begin), while being able to know [when it is done](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#OnFinished), and be able to [end it prematurely](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#End) if necessary.
# Table of Contents
## Events
| Name                                                                                   | Description                             |
| -------------------------------------------------------------------------------------- | --------------------------------------- |
| [OnFinished](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#OnFinished) | Callback for when the sequence finishes |
## Methods
| Name         | Description                          |
| ------------ | ------------------------------------ |
| [Begin()](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#Begin) | Begins the sequence                  |
| [End()](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#End)   | Requests the sequence to be finished |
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
#### Remarks
How long it takes for the sequence to be finished and call [OnFinished](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#OnFinished) depends of the implementation; it can end immediately, or can take some more time. If you want to do something only after the sequence is finished, it is safer to wait for the [OnFinished](https://github.com/Leniton/Floorplan/wiki/ISequence-Interface#OnFinished) callback before doing them
# Examples
## Example 1
A simple message wait sequence
```csharp
// MessageSequence shown below
ISequence sequence = new MessageSequence("Please wait a second.",1000);
sequence.OnFinished += OnWaitMessageDone;
sequence.Begin();

void OnWaitMessageDone()
{
	Console.WriteLine("Thanks for the patience.");
}
```

```csharp
public class MessageSequence : ISequence
{
    public event Action OnFinished;
    
    private string _message;
    private int _sleepTime;
    
    public MessageSequence(string message, int sleepTime)
    {
	    _message = message;
	    _sleepTime = sleepTime;
    }
    
    public void Begin()
    {
	    Console.WriteLine(_message);
	    Thread.Sleep(_sleepTime);
	    OnFinished?.Invoke();
    }
    
    public void End()
    {
	    OnFinished?.Invoke();
    }
}
```
# See More
[Extension methods](https://github.com/Leniton/Floorplan/wiki)