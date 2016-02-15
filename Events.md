# Events

This is one of the main features of the framework. See the [task queue wiki](https://github.com/gautier-lefebvre/cppframework/wiki/Task-queue) to have a better understanding of how events and their callbacks are handled.

## Register / Unregister

When you attach an event to an object, you need to register it to the `fwk::EventManager`.
When you detach that event, to need to unregister it from the `fwk::EventManager`.

## Subscribe / Unsubscribe

When subscribing to an event, you can pass a callback method which will be called when the event is fired. You also need to pass a "key", used to identify the subscriber.

You will need to pass the same key when unsubscribing.

Be careful to always unsubscribe upon destruction of your object.

## Example

### Event declaration and registration

```
class Foo {
    // declare event (the anonymous struct is not mandatory)
    struct {
        fwk::EventHandle* onChangeEvent;
    } events;

    Foo(void);
    ~Foo(void);
};
```

```
Foo::Foo(void):
    events({
        // get EventHandle object from the pool
        fwk::EventHandle::getFromPool()
    })
{
    // register
    this->events.onChangeEvent->registerToManager();
}

Foo::~Foo(void) {
    // unregister
    this->events.onChangeEvent->unregisterFromManager();

    // return event to pool
    fwk::EventHandle::returnToPool(this->events.onChangeEvent);
}
```

### Declare event arguments

If you want to pass arguments when firing an event, you need to create a pooled class inheriting from `fwk::IEventArgs`.

```
class IntEventArgs :public fwk::IEventArgs, public fwk::APooled<IntEventArgs> {
    int value;

    void init(int);

    virtual void reinit(void); // from fwk::APooled

    // return IntEventArgs to its pool
    virtual void cleanup(void); // from fwk::IEventArgs
};
```

```
void IntEventArgs::init(int value) {
    this->value = value;
}

void IntEventArgs::reinit(void) {
    // operation done when sending the IntEventArgs object back to its pool.
}

void IntEventArgs::cleanup(void) {
    // return the object to its own pool.
    IntEventArgs::returnToPool(this);
}
```

### Event subscription and unsubscription

```
class Bar {
    void init(const Foo&);
};
```

```
Bar::init(const Foo& foo) {
    foo.events.onChangeEvent->subscribe(
        [] (const fwk::IEventArgs* ptr) -> void {

            const IntEventArgs* args = reinterpret_cast<const IntEventArgs*>(ptr);

            std::cout << "event fired" << std::endl;
            std::cout << "value: " << args->value << std::endl;
        },     // callback
        this); // key
}
```

The given key identifies the subscriber in the `fwk::EventManager`. Giving this key a second time for the same event would overwrite the previous callback.

You will need this key to unsubscribe from the event.

You can give the same key for multiple events, as long as you don't use the same key for the same event.

### Event firing

#### Create the arguments

```
int val = 10;
IntEventArgs* args = IntEventArgs::getFromPool(val);
```

#### Asynchronous

```
Foo foo;
Bar bar;

// subscribe to the event
bar.init(foo);

foo.events.onChangeEvent->fireAsync(args);
```

Note that the above code would not work, since Foo and Bar wouldn't exist anymore when the callback is called (the event firing is added to the task queue).

#### Synchronous

```
Foo foo;
Bar bar;

// subscribe to the event
bar.init(foo);

foo.events.onChangeEvent->fireSync(args);
```

This code would work since the callback would be called directly in `fireSync`.
