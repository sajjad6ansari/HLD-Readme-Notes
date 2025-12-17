
### **System Design Masterclass -  02: Real-Time Communication & Architecture Basics**

### **1. Visualizing the Network Stack (Recap & Deep Dive)**

To understand system design, we must visualize how data flows from our application code down to the network.

**The Flow:**
1. **Application Layer (Your Code):** You write code (C++, Java, JS) to send a request (e.g., an HTTP GET request). You define the IP (Address) and Port (Process/App identifier).
2. **Transport Layer (TCP/UDP):** The App layer hands this data to the Transport layer.
3. **Connection Establishment:** The Transport layer performs the **3-Way Handshake** (SYN, SYN-ACK, ACK) to create a "pathway" or connection.
4. **Memory Allocation:** On the server side, every connection takes up memory (RAM). This is why managing the number of active connections is crucial for server health.
5. **Data Transmission:** The Application layer doesn't care *how* the data is broken down (segmentation); that is the Transport layer's job. The Server then reassembles (parses) this data back into the Application layer format (Headers, Body, etc.).



### **2. The Core Problem: Real-Time Communication**

**The Standard Model:** Client-Server architecture is typically **Request-Response**. The Client asks, and the Server answers.

**The Problem:** How does the Server send data to the Client *without* the Client asking for it first?

* *Examples:* WhatsApp messages, Live Cricket Scores, Stock Market updates (Zerodha/Binance), Discord notifications.
* *Naive Solution:* Can we store all Client IPs on the Server and push messages?
* **No.** IPs are dynamic (change frequently), NAT/Firewalls hide true IPs, privacy concerns, and it is impossible to scale maintenance of a list of millions of client IPs.



We need specific techniques to solve "Server-to-Client" data exchange.

### **3. Technique 1: Short Polling**

**Concept:** The Client repeatedly asks the Server, "Do you have data?" at fixed intervals (e.g., every 5 seconds).

* **Mechanism:**
1. Client sends request.
2. Server responds immediately (either with data or "No new data").
3. Client waits X seconds.
4. Client repeats step 1.


* **Pseudo-Code Logic:**
```text
Function InitiateShortPolling():
    Loop Forever:
        FetchData()
        Wait(5 seconds)

```


* **Disadvantages:**
* **Not Real-Time:** There is a lag. If data arrives at the server at second 1, and the client polls at second 5, there is a 4-second delay.
* **Resource Waste:** Creates high network traffic and server load. Most requests return "Empty/No Data."
* **Connection Overhead:** A new HTTP/TCP connection is often established for every request (unless Keep-Alive is optimized), involving repeated handshakes.




### **4. Technique 2: Long Polling**

**Concept:** A smarter version of polling. The Client sends a request, and the Server **holds** the connection open until data is available.

* **Mechanism:**
1. Client sends request.
2. Server does **not** respond immediately if it has no data. It keeps the connection open (hangs).
3. As soon as data arrives (or a timeout occurs), the Server responds.
4. The Client receives data and **immediately** sends a new request to reopen the loop.


* **Pseudo-Code Logic:**
```text
Function InitiateLongPolling():
    Response = HTTP_Request()
    If (Response == 200 OK OR Timeout):
        ProcessData()
        InitiateLongPolling() // Recursive call immediately

```


* **Advantages:** Near real-time (latency is reduced compared to short polling), less server load than short polling (fewer total requests).
* **Disadvantages:**
* Still has HTTP Header overhead (cookies, metadata) for every exchange.
* Keeps connections open, consuming server memory.
* Timeouts must be managed (Server can't hold connection forever).



### **5. Technique 3: WebSockets (The Gold Standard)**

**Concept:** A **Bi-directional, Full-Duplex** communication channel over a single, persistent TCP connection.

* **The Handshake (The "Upgrade"):**
1. Client sends a standard HTTP Request with a special header: `Connection: Upgrade` and `Upgrade: websocket`.
2. Server responds with Status Code **101 Switching Protocols**.
3. The connection is upgraded from HTTP to the WebSocket Protocol (ws:// or wss://).


* **Mechanism:**
* **Bi-Directional:** Both Server and Client can send messages to each other at any time independently.
* **Low Overhead:** Once the connection is established, data is sent in binary or text frames without heavy HTTP headers.
* **Heartbeat:** Uses a "Ping-Pong" mechanism to ensure the connection stays alive.


* **Use Cases:** Chat Apps (WhatsApp), Multiplayer Games, Collaborative Editing (Google Docs).
  

### **6. Technique 4: Server-Sent Events (SSE)**

**Concept:** A **Uni-directional** communication channel where the Server streams data to the Client.

* **Mechanism:**
1. Client sends a standard HTTP GET request.
2. Server keeps the connection open and pushes a stream of events.
3. Content-Type is `text/event-stream`.
4. Data is sent as text blocks (Events) with IDs and Payloads.


* **Comparison:**
* **WebSockets:** Bi-directional (Client <-> Server).
* **SSE:** Uni-directional (Server -> Client only).


* **Use Cases:** Live Cricket Scores, Stock Market Tickers, News Feeds (where the client doesn't need to send data back).


### **Summary Comparison Table**

| Feature | Short Polling | Long Polling | WebSockets | Server-Sent Events (SSE) |
| --- | --- | --- | --- | --- |
| **Direction** | Client pulls | Client pulls (holds) | Bi-directional | Uni-directional (Server pushes) |
| **Connection** | New per request | Persistent (mostly) | Single Persistent | Single Persistent |
| **Real-Time** | Low (Laggy) | Medium/High | High | High |
| **Overhead** | High (Headers) | High (Headers) | Low (Light frames) | Medium (Text stream) |
| **Use Case** | Weather App | Simple Notifs | Chat, Gaming | Live Feeds, Scores |


### **7. Introduction to Architecture: Monolith vs. Microservices**

The class concluded with an introduction to the two main architectural styles.

**A. Monolithic Architecture**

* **Definition:** A single, massive code base where all modules (Login, Payment, Orders, Cart) are packed into one executable/deployable unit.
* **Pros:** Easy to develop initially, easy to test (one app), easy to deploy (one file).
* **Cons (When scaling):**
* **Single Point of Failure:** If the "Payment" code crashes, the whole app might crash.
* **Deployment Hell:** Changing one line of code requires redeploying the entire massive application.
* **Scaling:** You cannot scale just the "Order" module; you have to duplicate the entire giant server.



**B. Microservices Architecture**

* **Definition:** The application is broken down into small, self-contained services (modules) that communicate with each other.
* **Structure:** One server for Payments, one server for Users, one server for Orders.
* **Note:** Amazon Prime Video recently moved *from* Microservices *to* Monolith for a specific use case to save costs, proving that "Microservices are not always the answer." It depends on the use case.
