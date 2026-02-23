****Context****
The system architecture requires that backend services perform outbound HTTP requests to internal APIs. The security and performance requirements specify that these requests must support asynchronous execution and HTTP 2.0 where available. Since we use Python and FastAPI in the backend, a client library compatible with asynchronous execution is required. Alternatives such as urllib were considered, but are synchronous and would block execution threads, reducing scalability.


****Decision****
No decision

****Status****
Waiting for approval

****Consequences****
This decision introduces a dependency on a third-party library for outbound HTTP communication. It also requires developers to understand asynchronous programming concepts when interacting with external services. However, it enables non-blocking requests, connection reuse, and HTTP 2.0 support, which improves performance and scalability of the system.

