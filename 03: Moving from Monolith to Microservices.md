# **System Design Masterclass - Lecture 3: Moving from Monolith to Microservices**

## **1. Introduction & Recap**

* **Progress:** This marks the end of Week 1 (1/5th of the course). Networking basics are largely covered.
* **Goal:** To understand system architecture evolution, specifically the transition from Monolithic to Microservices architecture, migration patterns, and inter-service communication.



## **2. Architectural Evolution: Monolith vs. Microservices**

### **A. Monolithic Architecture**

Imagine building a clone of **Zerodha** (a stock brokerage app).

* **Modules Required:**
* Signup / User Management
* Authentication (Login/KYC)
* Buy/Sell Transactions
* Market Data (Live stock prices)
* Reports (Profit/Loss, Dashboard)
* Payments (Add funds)
* Notifications
* Logging & Monitoring


* **Initial Setup:**
* **Single Codebase:** All modules (Signup, Payments, Reports, etc.) reside in one large project/repository.
* **Deployment:** One executable file running on one server.


* **Pros (When the system is small/new):**
* **Easy Development:** No complex setup, just one codebase.
* **Easy Testing:** End-to-end testing is straightforward.
* **Easy Deployment:** Deploying one file is simple.
* **Easy Debugging:** Logs are in one place; execution flow is easy to trace.
* **Performance:** Fast internal function calls (no network latency).


* **The Problem (Scaling Issues):**
* **Scalability:** As user base grows (e.g., 20,000+ users), the single server struggles. While you can add a **Load Balancer** and replicate the monolith, you cannot scale specific modules independently (e.g., if only "Market Data" is heavy, you still have to duplicate the *entire* monolith).
* **Development Speed:** With a large team (50+ devs), merge conflicts and dependency issues become a nightmare.
* **Reliability (Single Point of Failure):** A bug in a minor module (e.g., Logging) can crash the entire application (including critical Payments).
* **Tech Flexibility:** You are locked into one technology stack (e.g., if started in Java, you can't easily write the Analytics module in Python).
* **Deployment:** Even a small change requires redeploying the entire massive application.



### **B. Microservices Architecture**

* **Definition:** A collection of small, self-contained, loosely coupled services, often organized by **business functionality** (e.g., separate servers for Auth, Payments, Reports).
* **Pros:**
* **Agility:** Independent teams can work on separate services without blocking each other.
* **Scalability:** Services can be scaled independently (e.g., 5 servers for Market Data, 2 for Auth).
* **Tech Flexibility:** Each service can use the best tool for the job (e.g., Python for Analytics, Java for Payments, C++ for low-latency trading).
* **Reliability:** Fault isolation—if the "Logging" service crashes, "Payments" keep working.
* **Independent Deployment:** You can deploy the "Reports" service without touching the rest of the system.


* **Cons (The Trade-offs):**
* **Complexity:** Managing distributed systems is hard (infrastructure cost, team coordination).
* **Inter-service Communication:** Function calls are replaced by network calls (latency, failure handling).
* **Debugging:** Tracing a request across 5 different services is difficult (Distributed Tracing required).
* **Data Consistency:** Maintaining data integrity across distributed databases is challenging.



## **3. Migration Patterns: Monolith to Microservices**

Migrating is a massive, multi-year effort (e.g., Netflix took years). You don't rewrite everything at once.

### **Pattern 1: Strangler Fig Pattern**

* **Concept:** Slowly replace the Monolith by moving one functionality at a time to a new Microservice, eventually "strangling" the old system until it disappears.
* **Process:**
1. **Identify:** Pick one module to migrate (e.g., **Reports**).
2. **Implement:** Build a new "Reports Microservice."
3. **Redirect (The Proxy):** Introduce a **Reverse Proxy** or **API Gateway** in front.
* If the request is for `/reports`, the Proxy sends it to the new **Reports Microservice**.
* All *other* requests go to the **Legacy Monolith**.


4. **Repeat:** Pick the next module and repeat until the Monolith is empty.


* **Parallel Run (Safety Net):** For critical systems, send the request to *both* the Monolith and the new Microservice. Compare the results. If they match, the new service is working correctly.

### **Pattern 2: Branch by Abstraction**

* **Concept:** Used when the codebase is tightly coupled. You refactor the code internally before splitting it out.
* **Process:**
1. **Refactor:** Create an **Abstraction Layer** (Interface) within the Monolith for the module you want to move (e.g., Notifications).
2. **Implement:** Create a new "Notification Service."
3. **Switch:** Change the Abstraction Layer code to call the external "Notification Service" instead of the internal module logic.
4. **Cleanup:** Remove the old internal module code.





## **4. Inter-Service Communication: RPC & gRPC**

### **The Problem with REST/JSON for Internal Calls**

* In a Monolith, modules communicate via **local function calls** (fast).
* In Microservices, they communicate over the **network**.
* Using standard HTTP REST (JSON) for internal communication is inefficient:
* **Overhead:** JSON is text-based and bulky. Forming headers/bodies for every internal call is expensive.
* **Latency:** Parsing text/JSON is slower than binary.



### **The Solution: RPC (Remote Procedure Call)**

* **Concept:** Allows a program to call a function on a **different machine** as if it were a **local function call**. The developer writes code that looks like a function call, and the underlying system handles the network complexity.

### **gRPC (Google Remote Procedure Call)**

* **Definition:** A high-performance, open-source RPC framework developed by Google.
* **Key Features:**
* **Binary Encoding (Protocol Buffers):** Instead of bulky JSON text, gRPC uses **Protobufs** to serialize data into binary (0s and 1s). It is ~5x faster and smaller than JSON.
* **HTTP/2 Transport:** Built on top of **HTTP/2**, enabling:
* **Multiplexing:** Multiple requests over a single TCP connection.
* **Bi-directional Streaming:** Client and Server can stream data simultaneously.


* **Language Agnostic:** Supports code generation for C++, Java, Python, Go, etc. A Java service can easily call a Python service.


* **Use Case:** Ideal for **internal communication between Microservices** (low latency, high volume).
* **Limitations:** Not widely used for **Browser-to-Backend** communication because browsers do not fully support the gRPC stack/HTTP2 features required. For web clients, standard REST/GraphQL is still preferred.



## **5. Event-Driven Communication: Webhooks**

### **The Problem: Talking to Third-Parties**

* Imagine Zerodha needs to know when a stock price hits  on the Stock Exchange.
* **Polling (Bad):** Zerodha repeatedly asks the Exchange "Is price X? Is price X?". The Exchange will block Zerodha for spamming.
* **Long Polling/WebSockets (Impractical):** The Stock Exchange won't allow millions of open persistent connections from third parties.

### **The Solution: Webhooks**

* **Concept:** "Don't call us, we'll call you." (Reverse API).
* **Mechanism:**
1. **Register:** Client (Zerodha) registers a **Callback URL** (Webhook URL) with the Server (Stock Exchange) for a specific event (e.g., "Notify me when Price = X").
2. **Trigger:** When the event occurs at the Stock Exchange...
3. **Notify:** The Stock Exchange makes an HTTP POST request to Zerodha's registered Callback URL with the data.


* **Use Cases:**
* **CI/CD:** GitHub notifies Jenkins/Deployment server when code is pushed.
* **Payments:** Stripe/PayPal notifies your backend when a payment succeeds.
* **E-commerce:** Shopify notifies a shipping provider when an order is placed.



## **6. Summary of Communication Patterns**

| Pattern | Direction | Connection | Use Case |
| --- | ---  | --- | ---  |
| **REST (HTTP 1.1)** | Request/Response | Short-lived | Web Client -> Backend |
| **gRPC (HTTP/2)** | Request/Response (Binary) | Persistent (Multiplexed) | Microservice -> Microservice (Internal) |
| **WebSockets** | Bi-Directional | Persistent (Stateful) | Chat Apps, Real-time Gaming |
| **Webhooks** | Event-Driven (Push) | Stateless (Callback) | Third-Party Event Notification (GitHub, Stripe) |
| **SSE** | Server -> Client Stream | Persistent | Live Feeds, Stock Tickers |
