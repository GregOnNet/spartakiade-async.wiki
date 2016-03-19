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

## Context capturing

You are allowed to turn off the context capturing in a async execution contex.

```csharp
OperationAsync().ConfigureAwait(false);
```

> When you provide internal APIs you schould use `ConfigureAwait(false)` to avoid DeadLocks.
> Do not provide sync & async APIs it is not worth the effort and leads into code redundancy. First think about the benefit providing different kinds of APIs.

## Simulate SynchronizationContext in UnitTest

```csharp
SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext());
```

## Provide synchronous opertaions as asyn API

```csharp
public async Task Operation()
{
  // synchronuous operations
  return Task.CompletedTask
}
```

## Run async in sync context (eg. Console)

```csharp
public static void Main()
{
  AsyncOperation().GetAwaiter().GetResult();
}
```