# HttpClient

The framework offers you the possibility to send requests to servers using the cURL library.

You first create your connections and send requests.
Requests are queued, and handled in the order you created them.

You can allow request pipelining when creating your connection, but this can make the responses handled in the wrong order.

## Initialize the Http module

See the [System](https://github.com/gautier-lefebvre/cppframework/wiki/Initialize-the-framework) wiki.

```c++
int main(void) {
    fwk::System* framework = new fwk::System();

    framework->initHTTP("MyUserAgentString");

    framework->run();
    delete framework;
}
```

## Create connection

```c++
fwk::HttpConnection* connection = fwk::HttpClient::get().initConnection(
    "localhost",             // hostname of the server
    80,                      // port of the server
    fwk::HttpProtocol::HTTP, // protocol used (http/https/ftp)
    true);                   // enable pipelining requests
```

## Create request

```c++
fwk::HttpRequest* request = fwk::HttpRequest::getFromPool();

// route to call
request->url = "/resource";
// method of the http request
request->method = "GET";
```

### Body

To set the HTTP request body, you can fill the `request->body` attribute. It is a `fwk::ByteArray` (see the [ByteArray wiki](https://github.com/gautier-lefebvre/cppframework/wiki/ByteArray)).

### Headers

You can set headers using the `request->headers` attribute. The headers are a `std::map<std::string, std::string>`.

### Send file

Note that sending a file makes the connection ignore the request body.
To send a file, use this:
```c++
request->file.isFile = true;
request->file.filepath = "/path/to/file";
```

## Send asynchronous request

You can set callbacks to your request, one for success (http status < 400), one for error (http status >= 400) and one to clean resources (see the tasks wiki).

```c++
// set the request as asynchronous (this is the default).
request->asynchronous.isAsynchronous = true;

// set callbacks
request->success = [] (const fwk::HttpResponse *response) -> void {
    // success callback.
};

request->error = [] (const fwk::HttpResponse *response) -> void {
    // error callback.
};

request->clean = [] (void) -> void {
    // clean resources allocated for the request.
};

// send the request
connection->sendRequest(request);
```

The response will be handled by one of the worker threads.

## Send synchronous request

```c++
// set the request synchronous.
request->asynchronous.isAsynchronous = false;

connection->sendRequest(request);

// wait for the request to be processed.
if (request->wait()) {
    // handle the response (request->response).
} else {
    // the request was not sent (framework shutting down...).
    // clean up resources.
}

// cleanup the request
fwk::HttpRequest::returnToPool(request);
```

## Handling a response

The response contains a validity check : `response->_isValid` is `true` only if the request was read successfully.

If there was any issue sending the request or reading the response, `response->_isValid` is set to `false` and the `response->status` is set to `1000` (arbitrary code, meaning `INVALID_RESPONSE` here). The error message is set in the `response->reason`.

The response contains a status (`response->status`) corresponding to the http status received.

Note that CURL does not support getting the http reason (`OK`, `Not Found`, `Bad Request`, etc.), so the recovery of the reason is a bit hacky: it asserts that the status line (i.e. HTTP[VERSION] [STATUSCODE] [REASON]) is always the first read header. There should be no problem using it.

The body and headers are used the same way as the `fwk::HttpRequest`.
