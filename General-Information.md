## RESTful Services

The CTAP api is implemented under the RESTful service framework, which means clients interact with the api by sending HTTP requests to the api paths. Each functionality of the api is hosted under a specific path. Different HTTP request actions trigger different functionalities of the api. The most commonly used HTTP actions are GET, POST, PUT, DELETE and OPTIONS. 

## Sending HTTP Requests

To access the api, all you need to do is send an HTTP request from the client to the api server. For example, the language detection function is hosted under /annotators/language_detector/*. If you want to detect the language with which your document is written, you may send a POST request to that path /annotator/language_detector with the content body in the specified format. If you are not sure about what you HTTP actions are allowed at this path. You could send an OPTIONS request to the path and get an `Allowed`  response header.

HTTP request can be sent with any client technology that supports the HTTP protocol. For example, from the command line one could use tools like `wget` or `curl`. In java, HTTP requests could be sent with the Apache HttpClient package or the HTTP client component of Jetty.

(some examples will be added later)

## Data format

The CTAP api uses the json+collection format for sending data back and forth from the api server and client. The json+collection format is quite self-explanatory so little additional documentation is needed. It offers a consistent data transmission scheme between the server and the client. However, as with other data format (e.g. json, xml), the client is responsible for extracting and transforming the data to a human-readable format.

(some examples will be added later)
