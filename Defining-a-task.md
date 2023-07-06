## Defining a Task

Tasks in C# are units of work that can be executed asynchronously on separate threads.

### Inline Tasks

Tasks can be created inline using the `Task.Run` method:

```csharp
Task t = Task.Run(() => {
    // Code to run in the task here
    Console.WriteLine("Running in a task");
});
```
This method takes a delegate (in this case, a lambda function) and executes it on a separate thread.

If your task includes asynchronous operations, you can use `async` and `await` within your delegate:

```csharp
Task t = Task.Run(async () => {
    // Async code to run in the task
    await API.Post("Hello");
});
```
Note the `async` keyword before the lambda function, which allows the use of `await` inside the function.

For tasks that produce a result, use `Task<TResult>`:

```csharp
Task<double> t = Task.Run(async () => {
    // Async code to run in the task
    double appleWeight = await API.FetchWeight(Apple);
    return appleWeight;
});
```
In this example, `Task<double>` indicates that the task will produce a result of type `double`.

### Task Functions

You can also define tasks as separate functions:

```csharp
public static Task SayHello()
{
    Debug.WriteLine("Hello");
}
```
In this example, `SayHello` is a task function that writes "Hello" to the debug console.

If your task function includes asynchronous operations, you should define the function as `async`:

```csharp
public static async Task SendMessage(string message)
{
    await Api.Send(message);
}
```
The `async` keyword indicates that the function contains asynchronous operations that should be awaited.

Finally, task functions can produce results as well:

```csharp
public static async Task<string> ReceiveMessage()
{
    string result = await Api.Receive();
    return result;
}
```
In this example, `ReceiveMessage` is a task function that retrieves a message asynchronously and returns it.
