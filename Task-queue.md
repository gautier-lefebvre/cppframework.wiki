# Task queue

The task queue is what the framework revolves around. Events, http responses, simple tasks, periodic tasks, they are all put in the task queue and handled by the worker threads in the order they are put in the queue.

This implies that every task added to the task queue (through the `fwk::WorkerManager`) will be handled *asynchronously* by default.

Asynchronous tasks may pose a problem for certain implementations, this is why http requests and events may be fired synchronously. Periodic tasks are by nature asynchronous, and synchronous simple tasks would be useless.
