# Tasks and WorkerManager

See the [task queue wiki](https://github.com/gautier-lefebvre/cppframework/wiki/Task-queue) for a better understanding of how tasks are handled by the framework.

## Initialize the WorkerManager

### Enable DelayedTask

See the [System](https://github.com/gautier-lefebvre/cppframework/wiki/Initialize-the-framework) wiki.

```c++
int main(void) {
    fwk::System* framework = new fwk::System();

    framework->initWorkerThreads(
        3,     // 3 worker threads
        true); // enable DelayedTask thread

    framework->run();
    delete framework;
}
```

### Disable DelayedTask

If you don't need DelayedTasks, you can disable the feature to preserve some resources.

Note that the feature is disabled by default.

```c++
int main(void) {
    fwk::System* framework = new fwk::System();

    framework->initWorkerThreads(
        3,      // 3 worker threads
        false); // disable DelayedTask thread

    framework->run();
    delete framework;
}
```

## EventTask

See the [Events wiki](https://github.com/gautier-lefebvre/cppframework/wiki/Events). `fwk::EventTask` objects are how the fired events are stored in the task queue, but you don't need to use them directly.

## HttpTask

See the [HTTP client wiki](https://github.com/gautier-lefebvre/cppframework/wiki/HttpClient). `fwk::HttpTask` objects contain the `fwk::HttpResponse` to a `fwk::HttpRequest`. You don't need to use them directly either.

## SimpleTask

This is the simplest way to start operations on a worker thread. You simply need to provide a function with the signature `std::function<void (void)>` to be executed.

If you need to cleanup resources allocated for the `fwk::SimpleTask` callback, you can set a `cleanup` function which will be called only **if the framework is being shut down before the task is executed**. (Changing from v0.3.0, the cleanup function is always called, regardless of the framework being shut down or not)

In itself, a `fwk::SimpleTask` has 2 main advantages:
1. switch to a worker thread instead of main thread.
2. create a `fwk::DelayedTask` easily.

You can pass arguments to your functions by using C++11 lambda functions and their variable capture.

```c++
fwk::SimpleTask* task = fwk::SimpleTask::getFromPool(
    [] (void) -> void {
        // callback
    },
    [] (void) -> void {
        // cleanup
    });

fwk::WorkerManager::get().addTask(task);

// or

fwk::WorkerManager::get().addSimpleTask(
    [] (void) -> void {
        // callback
    },
    [] (void) -> void {
        // cleanup
    });

```

## PeriodicTask

You can make a callback be executed at regular interval by creating a `fwk::PeriodicTask`.

Like the `fwk::SimpleTask`, pass arguments to the callback using C++11 lambda functions.

The callback function is called at regular interval. The cleanup function is called when the framework is being shut down, and when you cancel `fwk::PeriodicTask`.

### Cancel the PeriodicTask

To cancel the PeriodicTask, you have to call its `stop` method.

```c++
fwk::PeriodicTask* periodicTask = fwk::PeriodicTask::getFromPool();

periodicTask->init(
    [&] (void) -> void {
        // stop executing the task at regular intervals.
        periodicTask->stop();
    },
    [] (void) -> void {
        // cleanup
    },
    std::chrono::seconds(5), // execute the callback every 5 seconds
    true); // start executing now (false = 1st execution in 5 seconds)

fwk::WorkerManager::get().addTask(periodicTask);
```

## DelayedTask

A `fwk::DelayedTask` executes any `fwk::ATask` subclass after a given delay, or at a given time point.
If the delay is negative, or the given time point is before the current time, the task is executed without delay.

```c++
fwk::SimpleTask *simpleTask = fwk::SimpleTask::getFromPool(
    [] (void) -> void {
        std::cout << "task callback called" << std::endl;
    });

// execute the SimpleTask in 30 seconds.
fwk::WorkerManager::get().addDelayedTask(
    simpleTask,
    std::chrono::seconds(30)).
```
