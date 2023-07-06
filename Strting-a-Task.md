# Starting a Task

Tasks in C# are typically started as soon as they are created. However, you can also create a task and start it separately. This page will outline the different ways to start tasks in C#. 

## Starting a Task Upon Creation

The simplest and most common way to start a task is upon its creation using `Task.Run`:

```csharp
Task t = Task.Run(() => {
    // Code to run in the task here
    Console.WriteLine("Running in a task");
});
```

In this example, the task `t` starts immediately when it's created by `Task.Run`.

## Creating and Starting a Task Separately

While it's less common, you can also create a task without starting it immediately using the `Task` constructor, and then start it later using the `Start` method:

```csharp
Task t = new Task(() => {
    // Code to run in the task here
    Console.WriteLine("Running in a task");
});

// Later in the code
t.Start();
```

In this example, the task `t` is created but not started immediately. It's only started when `t.Start()` is called.

## Important Note

Once a task is started, it cannot be started again. Attempting to do so will throw an `InvalidOperationException`.

Additionally, `Task.Run` and `Task.Start` both schedule the task to run on the thread pool, which means they return immediately and do not block the calling thread.

## infinite loop background task
In some occasions you want to run a Task indefinitely, for this define a task as such:
```
async Task UpdateUI(CancellationToken token)
{
    while(!token.IsCancellationRequested)
    {
        /* do work... */
        await Task.Delay(1000);
    }
}
```

Important Note: You can now run the task as above but you will never be notified when it stops, breaks or crashes. It is fire and forget.
For this reason, you need to run the task like so:
```
Task t = Task.Run(() => {
    await UpdateUI();
}
update.ContinueWith(t =>
{
    if (t.exception != null)
    {
        // Force a debugger break on the UI thread when task ended unexpectedly
        Application.Current.Dispatcher.Invoke(() =>
        {
            throw new Exception("arbitrageBot UI Update task failed", t.Exception);
        });
    }
});
```
While the task runs in the background and does not Lock your application, it will execute ContinueWith when the task stops for whichever reason.

# Awaiting a Task

Awaiting a task is a way to signal that a piece of code depends on the completion of the task. 

## Awaiting a Single Task

You can await a task using the `await` keyword:

```csharp
Task t = Task.Run(async () => {
    // Async code to run in the task
    await API.Post("Hello");
});
await t;
```
In this example, `await t;` will pause the execution until task `t` has completed its execution.

If the task returns a result, you can fetch the result like this:

```csharp
Task<string> t = Task.Run(async () => {
    // Async code to run in the task
    string result = await API.Receive();
    return result;
});
string result = await t;
```
In this example, `string result = await t;` will pause the execution until task `t` has completed, and then assign the result to the `result` variable.

## Awaiting Multiple Tasks

You can await multiple tasks using `Task.WhenAll`:

```csharp
Task t1 = Task.Run(() => Console.WriteLine("Task 1"));
Task t2 = Task.Run(() => Console.WriteLine("Task 2"));

await Task.WhenAll(t1, t2);
```
In this example, `Task.WhenAll(t1, t2);` will pause the execution until both `t1` and `t2` have completed.

If the tasks return results, you can fetch the results like this:

```csharp
Task<string> t1 = Task.Run(async () => {
    string result = await API.Receive();
    return result;
});
Task<string> t2 = Task.Run(async () => {
    string result = await API.Receive();
    return result;
});

string[] results = await Task.WhenAll(t1, t2);
```
In this example, `string[] results = await Task.WhenAll(t1, t2);` will pause the execution until both `t1` and `t2` have completed, and then assign the results to the `results` array.
