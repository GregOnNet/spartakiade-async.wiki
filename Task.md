Use `Task.Run()` only for CPU-bound operations
`Task.Run()` uses the system's thread pool.

## ExceptionDispatchInfo

Get exception from an async operation.

```csharp
ExceptionDispatchIfno info;
try
{
  // Do soemethhing
}
catch(InvalidOperationxception e)
{
  info = ExceptionDispatchInfo.Capture(e)
}
info.Throw();
```