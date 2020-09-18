Let your class derive from `PresentationBase.ViewModel`. Create a backing field and make sure your property setter calls `SetProperty`.

```csharp
public class AwesomeViewModel : ViewModel
{
    private string _name;
  
    public string Name
    {
        get => _name;
        set => SetProperty(ref _name, value);
    }
}
```