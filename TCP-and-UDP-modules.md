# TCP and UDP modules

Both TCP and UDP modules allow you to create multiple servers and multiple clients.

They both offer events you can subscribe to. All events from these modules are *synchronous*.

See the [Events wiki](https://github.com/gautier-lefebvre/cppframework/wiki/Events) for a better understanding of how to subscribe to these events, and how to reinterpret the types of the events' arguments.

## TCP
### TCP Server
#### Bind server

```
// prepare server
uint16_t port = 4444;
const fwk::TcpManager::Server& server = fwk::NetworkManager::get().getTCP().createServer(port);

// bind and listen
fwk::NetworkManager::get().getTCP().run(server);
```

#### Events

The reason why you need to create your server, then run it, is to allow you to subscribe to events before they are fired, which would make you miss information.

All the events subscription below are between the `createServer` and `run` method calls.

##### On new client

```
server.events.onAccept->subscribe(
    [] (const fwk::IEventArgs* ptr) {
        const fwk::TcpSocketStreamEventArgs* args =
            reinterpret_cast<const fwk::TcpSocketStreamEventArgs*>(ptr);

        // the new client socket
        fwk::TcpSocketStream* socket = args->socket;
    },
    this); // key (see Events wiki)
```

##### On data received (+ extract data)

This example shows how to subscribe to the `onReceivedData` event, and how to extract the data received.

Remember that this event, as every other event from this module, is **synchronous**.

This means that your callback is called directly by the TCP/UDP input thread, so keep operations to a minimum. If you need bigger operations, you can use a `fwk::SimpleTask` (see the [Tasks wiki](https://github.com/gautier-lefebvre/cppframework/wiki/Tasks-and-WorkerManager)).

```
server.events.onReceivedData->subscribe(
    [] (const fwk::IEventArgs* ptr) {
        const fwk::TcpSocketStreamEventArgs* args =
            reinterpret_cast<const fwk::TcpSocketStreamEventArgs*>(ptr);

        // the client who sent the data
        fwk::TcpSocketStream* socket = args->socket;

        // create a ByteArray in which to extract the received data (if any).
        fwk::ByteArray* data = fwk::ByteArray::getFromPool();
        
        // extract the data
        socket->extractData(
            [] (const fwk::ByteArray& input) -> size_t {
                // in this callback, you go through the input ByteArray
                // to find the length of the message you are trying to extract

                // in this example, we extract the complete buffer
                return input.getSize();
            },
            data);

        // the data ByteArray is now filled with the data received on the socket.

        // [Use the data]

        // Return the ByteArray to its pool if you no longer need it
        fwk::ByteArray::returnToPool(data);
    },
    this); // key (see Events wiki)
```

##### On client closed

```
server.events.onClientClosed->subscribe(
    [] (const fwk::IEventArgs* ptr) {
        const fwk::TcpSocketStreamEventArgs* args =
            reinterpret_cast<const fwk::TcpSocketStreamEventArgs*>(ptr);

        // the client socket which closed
        fwk::TcpSocketStream* socket = args->socket;
    },
    this); // key (see Events wiki)
```

##### On server closed

The `fwk::TcpSocket` is the same as the `server.server` variable.

```
server.events.onClosed->subscribe(
    [] (const fwk::IEventArgs* ptr) {
        const fwk::TcpSocketEventArgs* args =
            reinterpret_cast<const fwk::TcpSocketEventArgs*>(ptr);

        // the socket which closed
        fwk::TcpSocket* socket = args->socket;
    },
    this); // key (see Events wiki)
```

### TCP Client
#### Create client

```
// prepare client
std::string hostname = "localhost";
uint16_t port = 4444;
const fwk::TcpManager::Client& client = fwk::NetworkManager::get().getTCP().createClient(hostname, port);

// bind and listen
fwk::NetworkManager::get().getTCP().run(client);
```

#### Events

See [this](https://github.com/gautier-lefebvre/cppframework/wiki/TCP-and-UDP-modules#events).

##### On data received

Same as [server data received](https://github.com/gautier-lefebvre/cppframework/wiki/TCP-and-UDP-modules#on-data-received--extract-data).

##### On socket closed

```
client.events.onClosed->subscribe(
    [] (const fwk::IEventArgs* ptr) {
        const fwk::TcpSocketStreamEventArgs* args =
            reinterpret_cast<const fwk::TcpSocketStreamEventArgs*>(ptr);

        // the socket which closed
        fwk::TcpSocketStream* socket = args->socket;
    },
    this); // key (see Events wiki)
```

## UDP
### Server
### Client
