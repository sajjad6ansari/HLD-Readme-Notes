# System Design Masterclass: 01 – Networking Basics


## 1. Introduction to High-Level System Design (HLSD)

### Why Study System Design?

* **Industry Standard:** Major technology companies such as Google, Amazon, and Netflix have dedicated System Design interview rounds.
* **Shift in Experience Requirements:** Earlier limited to candidates with 3–4+ years of experience; now frequently asked even at ~1 year experience.
* **Core Goal:** Design systems that are **reliable, scalable, and efficient** in reading and writing data.


## 2. Client–Server Architecture

System design fundamentally begins with communication between two entities: **Client** and **Server**.

### Definition

* A **Request–Response** based architecture.
* **Client:** Sends a request (Web Browser, Mobile App, API Client).
* **Server:** Processes the request and returns a response.

### Relativity of Client and Server

The roles are **context-dependent**, not absolute.

* When a user requests a movie on Netflix, the **App Server** acts as the *Server*.
* When that same App Server fetches data from a **Database**, the App Server becomes the *Client* and the Database acts as the *Server*.


## 3. Networking in System Design

### Why Networking Knowledge Is Required

Modern systems use components such as **Load Balancers, Caches, Databases, and Microservices**. The most common interview question is:

> **How do these components communicate with each other?**

To manage complexity, networking is organized into **layered models**:

* **OSI Model** – 7 Layers
* **TCP/IP Model** – 4 Layers

For System Design interviews, deep knowledge of all layers is not required. Focus primarily on:

1. **Transport Layer** – How data is delivered
2. **Application Layer** – How applications interact


## 4. Transport Layer

### Core Responsibility

* End-to-end communication
* Breaks large data (files, video) into **segments**
* Ensures delivery across the network

### Major Transport Protocols

1. **TCP (Transmission Control Protocol)**
2. **UDP (User Datagram Protocol)**


### A. TCP (Transmission Control Protocol)

**Philosophy:** Reliability and control over speed

#### Key Characteristics

* Connection-oriented
* Reliable delivery (no data loss)
* Ordered packet delivery

#### 1. Connection Establishment – 3-Way Handshake

1. **SYN:** Client requests connection
2. **SYN-ACK:** Server acknowledges and responds
3. **ACK:** Client confirms – connection established

#### 2. Data Transmission

* **Reliability:** Receiver sends ACKs for received packets
* **Retransmission:** Missing ACK triggers resend
* **Flow Control:** Sliding Window mechanism avoids excessive ACKs

#### 3. Connection Termination – 4-Way Handshake

1. **FIN:** Initiator requests termination
2. **ACK:** Receiver acknowledges
3. **Wait State:** Receiver completes pending work
4. **FIN:** Receiver requests closure
5. **ACK:** Final acknowledgment – connection closed


### B. UDP (User Datagram Protocol)

**Philosophy:** Speed over reliability

#### Key Characteristics

* Connection-less (no handshake)
* No guarantee of delivery
* No packet ordering
* Supports broadcasting (one-to-many)


### C. TCP vs UDP (Interview-Critical Comparison)

| Feature        | TCP                                 | UDP                           |
| -------------- | ----------------------------------- | ----------------------------- |
| Type           | Connection-Oriented                 | Connection-less               |
| Reliability    | Guaranteed                          | Not Guaranteed                |
| Ordering       | Maintained                          | Not Maintained                |
| Speed          | Slower                              | Faster                        |
| Error Checking | Extensive                           | Basic                         |
| Retransmission | Yes                                 | No                            |
| Use Cases      | HTTP, Email, File Transfer, Banking | Video Streaming, Gaming, VoIP |

**Interview Question:** Does DNS use TCP or UDP?

**Answer:** DNS primarily uses **UDP** for speed. If packets are large or reliability is required, DNS switches to **TCP**.


## 5. Application Layer

### Role

* Topmost layer
* Provides services to applications such as browsers and email clients
* Depends on the Transport Layer

### Common Protocols

* HTTP / HTTPS
* FTP
* SMTP
* DNS


### A. HTTP (HyperText Transfer Protocol)

#### Evolution of HTTP

1. **HTTP 0.9**

   * Only GET
   * Plain text responses

2. **HTTP 1.0**

   * Headers, Status Codes, Media support
   * New TCP connection per request (inefficient)

3. **HTTP 1.1** (Most Widely Used)

   * Persistent connections (Keep-Alive)
   * Multiple requests over one TCP connection

4. **HTTP 2**

   * Multiplexing
   * Header compression

5. **HTTP 3** (2020)

   * Built on **QUIC**
   * Uses **UDP**
   * Lower latency and better performance on unstable networks


### B. HTTP Methods (API Design Basics)

1. **GET** – Retrieve data (Read-only, no body)
2. **POST** – Create resource (Non-idempotent)
3. **PUT** – Update/Replace resource (Idempotent)
4. **DELETE** – Remove resource


## 6. HTTPS (Secure HTTP)

### Purpose

Ensures:

* **Confidentiality** – Data privacy
* **Integrity** – Data not altered

### Encryption Types

1. **Symmetric Encryption**

   * Same key for encrypt/decrypt
   * Fast but difficult key sharing

2. **Asymmetric Encryption**

   * Public + Private key pair
   * Secure but computationally expensive

### HTTPS Hybrid Model

* Asymmetric encryption for key exchange
* Symmetric encryption for data transfer

### HTTPS Handshake Steps

1. Client Hello (TLS versions)
2. Server Hello + Digital Certificate
3. Certificate validation (CA check)
4. Session key encrypted with server public key
5. Secure symmetric communication begins

