Define a class, derive from `PresentationBase.ViewModelCommandAsync<>` and pass your ViewModel as the generic type.

Implement `ExecutionAsync` in the [async-await-pattern](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/#dont-block-await-instead).

`CanExecute` can be overridden just like in normal commands.

```csharp
public class AlertCommandAsync : ViewModelCommandAsync<AwesomeViewModel>
{
    protected override async Task ExecutionAsync(AwesomeViewModel parameter)
    {
        await Task.Run(() =>
        {
            System.Threading.Thread.Sleep(2000);
            System.Windows.MessageBox.Show("You clicked that button two seconds ago.");
        });
    }
}
```

Call `ExecuteAsync` to execute your command asynchronously.

Calling `Execute` executes your command in a _fire and forget_ kind of way. You will have to override `HandleUncaughtException`, if you wish for thrown exceptions to be handled.