# Signal

This class is only a wrapper over the C signals. What you must understand is that C signals suck. When a signal is "caught" by the program, it suspends the program main thread to call your signal handler instead.

This was intended to be used for shutting down the framework with the SIGINT signal (ctrl+c). This is why only the SIGINT signal is handled for now (any other signal can be added in the `Signal::Type` enum (`Library/Tool/Signal.hh`)).

To set a callback to a signal, use:
```c++
fwk::Signal::get().setCallback(
    fwk::Signal::Type::INT,
    [] (void) -> bool { return true; });
```

Do whatever you want in the callback (short of removing the callback). To remove the callback and reset the default one, make your callback return `false`.
