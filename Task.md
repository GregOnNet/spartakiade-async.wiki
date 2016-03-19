## await

Calling `await` means that at this point the Thread is free to do anything else until the Task returns it's result.

## Task.Run()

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

## Recap

* Use `async Task` instead of `async void`
* Use `ConfigureAwait(false)` for internal libraries
* Don't think in Threads, we just work with `Tasks`
* Return _hot Tasks_ instead of _cold Tasks_ meaning that the returned Task is already running (best practise).
* Async all the way, dont mex blocking and asynchronous Code

## Message Pump

A `message pump` gets messages from a queue and pushes them to our logic.

