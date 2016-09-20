# Events in v0.2.0

You should read how the [events work in v0.1.0](https://github.com/gautier-lefebvre/cppframework/wiki/Events) before reading this.

## Event declaration

**The event declaration now takes the arguments of the callback function as template parameter.**

```
class Foo {
    // declare event (the anonymous struct is not mandatory)
    // in this case the event callback will be a function with a function<void (int, int)> prototype.
    struct {
        fwk::EventHandle<int, int>* onChangeEvent;
    } events;

    Foo(void);
    ~Foo(void);
};
```

```
Foo::Foo(void):
    events({
        // get EventHandle object from the pool
        fwk::EventHandle<int, int>::getFromPool()
    })
{}

Foo::~Foo(void) {
    // return event to pool
    fwk::EventHandle<int, int>::returnToPool(this->events.onChangeEvent);
}
```

### Declare event arguments

**You don't need to declare the event arguments anymore.**

### Event subscription and unsubscription

**At subscription you now give a callback with the arguments given as template parameter of the EventHandle.**

```
class Bar {
    void init(const Foo&);
};
```

```
Bar::init(const Foo& foo) {
    foo.events.onChangeEvent->subscribe(
        [] (int value) -> void {
            std::cout << "event fired" << std::endl;
            std::cout << "value: " << value << std::endl;
        },     // callback
        this); // key
}
```

### Event firing

#### Create the arguments

**You no longer need to create the arguments wrapper.**
**You now call the fireSync and fireAsync methods directly with the arguments.**

#### Asynchronous

```
Foo foo;
Bar bar;

// subscribe to the event
bar.init(foo);

foo.events.onChangeEvent->fireAsync(10);
```

Note that the above code would not work, since Foo and Bar wouldn't exist anymore when the callback is called (the event firing is added to the task queue).

#### Synchronous

```
Foo foo;
Bar bar;

// subscribe to the event
bar.init(foo);

foo.events.onChangeEvent->fireSync(10);
```

This code would work since the callback would be called directly in `fireSync`.
