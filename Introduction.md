# Async & Dolls

## async

> You are free to do something else due the async process does its work

Asynchrounous Tasks can be scheduled.
The raise events to claim that they have finished their work or have problems.
Asynchronous tasks are more efficient than synchronous operations.

### CPU-bound

Per CPU one CPU-boud operation

### IO-bound

Per thread 0-n IO-Bound operations. The operation is queued inside the worker thread.

## Task

A Task can represent CPU-bound vs IO-bound work.
Task provides information about its sate und the result of the asynchronous operation.
Threads are executed by a thread. In this case a thread can be called as worker.

## concurrent

Multiple operations can run along side each other.

## parallel

Multiple operations can be run simultanuously.
Therefor the problem must be able to be splitted into seperate Tasks.

# conitnuation

A contnuation is a follow up task to another ansync operation.
This task is not forced to run instantly after completing the previous task.
A continuation represents a relation between to async operations.


```csharp
static async task IoBoundMethod() 
{
  using(var stream ...)
  using(var writer...)
  {
    await writer.WritLineAsync("42");
    // continuation
    writer.close();
    stream.close()
  }
}

```
