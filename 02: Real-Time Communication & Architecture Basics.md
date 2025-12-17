# System Design Masterclass – Day 2: Real-Time Communication & Architecture Basics

## 1. Visualizing the Network Stack (Recap & Deep Dive)

To design scalable systems, it is critical to visualize how data flows from application code down to the network.

### End-to-End Data Flow

1. **Application Layer (Your Code)**
   You write application logic (C++, Java, JavaScript, etc.) that sends a request (e.g., HTTP GET). At this layer, you define:

   * IP Address – Network location
   * Port – Process / Application identifier

2. **Transport Layer (TCP / UDP)**
   The Application Layer hands over data to the Transport Layer.

3. **Connection Establishment**
   For TCP, a **3-Way Handshake (SYN → SYN-ACK → ACK)** establishes a reliable connection.

4. **Memory Allocation on Server**
   Each active connection consumes server memory (RAM). Large numbers of open connections directly impact server health and scalability.

5. **Data Transmission & Parsing**

   * Transport Layer handles segmentation and packet delivery
   * Server reassembles packets and passes structured data (Headers, Body) back to the Application Layer

## 2. The Core Problem: Real-Time Communication

### Traditional Model

* Client–Server systems follow a **Request–Response** pattern
* Client initiates every interaction

### The Problem

How can the **Server send data to the Client without waiting for a request**?

### Real-World Examples

* WhatsApp messages
* Live Cricket Scores
* Stock Market updates (Zerodha, Binance)
* Discord notifications

### Why Not Push Using Client IPs?

* IP addresses are dynamic
* NAT and Firewalls hide real client IPs
* Privacy concerns
* Impossible to maintain millions of client IPs at scale

Hence, special communication techniques are required.

## 3. Technique 1: Short Polling

### Concept

The client repeatedly asks the server for updates at fixed intervals.

### Mechanism

Step-by-step flow:

1. Client sends request
2. Server responds immediately (data or no data)
3. Client waits for a fixed interval
4. Client repeats the request

### Pseudo-Code

Pseudo-code representation:

Function InitiateLongPolling():

• Send HTTP request
• If response is received OR timeout occurs:
– Process data
– Immediately send a new request

### Disadvantages

* Not truly real-time (high latency)
* Large number of unnecessary requests
* High network and server load
* Frequent connection establishment overhead


## 4. Technique 2: Long Polling

### Concept

Client sends a request and the server **holds the connection open** until data is available or a timeout occurs.

### Mechanism

Step-by-step flow:

1. Client sends request
2. Server waits if no data is available
3. Server responds when data arrives or timeout occurs
4. Client immediately sends a new request

### Pseudo-Code

```
Function InitiateLongPolling():
    Response = HTTP_Request()
    If (Response == 200 OK OR Timeout):
        ProcessData()
        InitiateLongPolling()
```

### Advantages

* Near real-time updates
* Reduced number of requests compared to short polling

### Disadvantages

* HTTP header overhead remains
* Server memory consumed by open connections
* Requires timeout management

## 5. Technique 3: WebSockets (Gold Standard)

### Concept

A **full-duplex, bi-directional** communication channel over a single persistent TCP connection.

### WebSocket Handshake (Upgrade Process)

1. Client sends HTTP request with headers:

   * `Connection: Upgrade`
   * `Upgrade: websocket`
2. Server responds with **101 Switching Protocols**
3. Protocol upgrades from HTTP to WebSocket (`ws://` or `wss://`)

### Characteristics

* Bi-directional communication
* Low overhead (lightweight frames)
* Persistent connection
* Ping–Pong heartbeat to keep connection alive

### Use Cases

* Chat applications (WhatsApp)
* Multiplayer games
* Collaborative tools (Google Docs)


## 6. Technique 4: Server-Sent Events (SSE)

### Concept

A **uni-directional** communication channel where the server continuously streams updates to the client.

### Mechanism

Step-by-step flow:

1. Client sends HTTP GET request
2. Server keeps connection open
3. Content-Type: `text/event-stream`
4. Server pushes text-based events with IDs and payloads

### WebSockets vs SSE

* **WebSockets:** Client ↔ Server (two-way)
* **SSE:** Server → Client (one-way)

### Use Cases

* Live sports scores
* Stock market tickers
* News feeds

## 7. Summary Comparison

The following table is **Word-friendly** and will paste cleanly into Microsoft Word as a proper table.

| Feature                  | Short Polling                  | Long Polling                      | WebSockets                       | Server-Sent Events (SSE)     |
| ------------------------ | ------------------------------ | --------------------------------- | -------------------------------- | ---------------------------- |
| **Direction**            | Client pulls repeatedly        | Client pulls and holds            | Bi-directional (Client ↔ Server) | Server pushes to client      |
| **Connection Type**      | New connection each time       | Mostly persistent                 | Single persistent connection     | Single persistent connection |
| **Real-Time Capability** | Low (laggy)                    | Medium to High                    | High (true real-time)            | High                         |
| **Overhead**             | High (many requests & headers) | High (headers + open connections) | Low (lightweight frames)         | Medium (text stream)         |
| **Common Use Cases**     | Weather apps                   | Simple notifications              | Chat, gaming, collaboration      | Live feeds, stock tickers    |

## 8. Architecture Basics: Monolith vs Microservices

### A. Monolithic Architecture

**Definition:**

A single large application containing all modules (Auth, Payments, Orders, Cart) in one deployable unit.

**Advantages:**

* Simple to build initially
* Easier testing
* Single deployment unit

**Disadvantages (At Scale):**

* Single point of failure
* Full redeployment for small changes
* Inefficient scaling (entire app must scale)


### B. Microservices Architecture

**Definition:**

Application is broken into small, independent services communicating over the network.

**Structure Example:**

* User Service
* Payment Service
* Order Service

**Key Insight:**

Microservices are **not always the best solution**. Even companies like Amazon Prime Video have reverted to Monoliths for certain workloads to reduce cost and complexity.
