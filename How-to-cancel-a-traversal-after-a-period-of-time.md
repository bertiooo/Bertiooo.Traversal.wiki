To cancel a traversal process after period of time, make use of a cancellation token. Here is what the implementation looks like:

```
using var tokenSource = new CancellationTokenSource();
CancellationToken ct = tokenSource.Token;

var task = root.Traverse()
	.Use(ct, false)
	.OnCanceled(() => ...)
	.WithAction(() => Thread.Sleep(110))
	.ExecuteAsync();

tokenSource.CancelAfter(100);
task.Wait();

Assert.Equal(TaskStatus.RanToCompletion, task.Status);
```
The second parameter of the `Use(ct, bool)` method defines, whether the task rans to completion or goes into the canceled state, when cancellation occurs.

Here is an example, where an exception will be thrown on cancellation:
```
using var tokenSource = new CancellationTokenSource();
CancellationToken ct = tokenSource.Token;

var task = root.Traverse()
	.Use(ct, true)
	.OnCanceled(() => ...)
	.WithAction(() => Thread.Sleep(110))
	.ExecuteAsync();

tokenSource.CancelAfter(100);
Assert.Throws<AggregateException>(() => task.Wait());
Assert.Equal(TaskStatus.Canceled, task.Status);
```
See [Task Cancellation](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation) for more information about how to work with the cancellation token.