<!-- HTTP Evolution — Short Detailed Notes -->
What is HTTP?

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used by clients (browsers) and servers to communicate over the web.

Browser
   ↓
HTTP Request
   ↓
Server
   ↓
HTTP Response
   ↓
Browser

<!-- HTTP Versions -->
Version	Year	Key Feature	Main Limitation
HTTP/0.9	1991	Simple GET, HTML only	No headers/status codes
HTTP/1.0	1996	Headers, status codes, multiple content types	New connection commonly needed per request
HTTP/1.1	1997	Persistent connections, better caching	Application-level HOL blocking
HTTP/2	2015	Multiplexing, binary framing, HPACK	Still depends on TCP
HTTP/3	2022	QUIC over UDP, independent streams	Requires QUIC support

<!-- 1. HTTP/0.9 — Basic Web -->
GET /index.html
        ↓
HTML response
Only GET
HTML documents only
No headers
No status codes
Extremely simple

<!-- 2. HTTP/1.0 — HTTP Becomes Practical -->

Added:
Request/response headers
Status codes (200, 404, etc.)
Content types (text/html, image/png, etc.)
Support for different resources

Problem:

Request → Response → Close
Request → Response → Close
Request → Response → Close

Repeated connections created overhead.

<!-- 3. HTTP/1.1 — Persistent Connections -->

Introduced keep-alive/persistent connections.

One TCP connection
      │
      ├── HTML
      ├── CSS
      ├── JS
      └── Images

Benefits:

Less connection overhead
Better performance
Host header
Better caching/control mechanisms

Problem: Head-of-Line (HOL) blocking could occur with HTTP/1.1 request ordering/pipelining.

<!-- 4. HTTP/2 — Multiplexing -->

Major improvement:

One TCP connection
       │
 ┌─────┼─────┐
 ↓     ↓     ↓
HTML  CSS    JS

Multiple streams can be interleaved over one connection.

Key features:

Multiplexing
Binary framing
Header compression (HPACK)
Stream prioritization
Server Push was introduced, but is no longer supported by major browsers

Important: HTTP/2 reduces application-level HOL blocking, but TCP can still cause transport-level HOL blocking when packets are lost.

<!-- 5. HTTP/3 — QUIC -->

Architecture:

HTTP/3
   ↓
 QUIC
   ↓
 UDP
   ↓
 IP

<!-- Key features: -->
QUIC instead of TCP
Independent streams
Better handling of packet loss
Faster connection establishment
Connection migration
Useful for mobile/changing networks

             <!-- Most Important Evolution -->
HTTP/0.9
   ↓
Simple GET
   ↓
HTTP/1.0
   ↓
Headers + Status Codes
   ↓
HTTP/1.1
   ↓
Persistent Connections
   ↓
HTTP/2
   ↓
Multiplexing + Binary Framing
   ↓
HTTP/3
   ↓
QUIC + UDP + Independent Streams
One-line memory trick

0.9 = Basic → 1.0 = Features → 1.1 = Keep Connection → 2 = Multiplex → 3 = QUIC.



                       <!-- Status Code  -->
1xx → INFORMATION
2xx → SUCCESS
3xx → REDIRECTION
4xx → CLIENT/REQUEST ERROR
5xx → SERVER ERROR


                <!-- Most Important Codes for Interviews -->
200 → OK
201 → Created
204 → No Content

301 → Permanent Redirect
302 → Temporary Redirect
304 → Not Modified

400 → Bad Request
401 → Authentication required/failed
403 → Forbidden
404 → Not Found
405 → Method Not Allowed
409 → Conflict
429 → Too Many Requests

500 → Internal Server Error
502 → Bad Gateway
503 → Service Unavailable
504 → Gateway Timeout