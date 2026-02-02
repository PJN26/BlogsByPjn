---
title: "TCP Working: 3-Way Handshake & Reliable Communication"
datePublished: Sun Feb 01 2026 13:50:43 GMT+0000 (Coordinated Universal Time)
cuid: cml3sticd000102l2eik5bpa0
slug: tcp-working-3-way-handshake-and-reliable-communication
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1769953783274/9f480f18-5c9c-4a13-a34f-dc6011cd9f87.png
tags: tcp, 3-way-handshake, chaiaurcode, chaicode, tcp-handshake, cohort2026

---

When you send data over the internet—open a website, download a file, or send an email—you expect the data to arrive **completely**, **correctly**, and **in order**.

But what if the internet had **no rules**?

Data packets could:

* arrive out of order
    
* get lost midway
    
* get duplicated
    
* or never reach the destination
    

That’s exactly the problem **TCP** was designed to solve.

## What Is TCP and Why Is It Needed?

**TCP (Transmission Control Protocol)** is a transport-layer protocol that ensures **reliable communication** between two devices on a network.

TCP is needed because the internet itself is **unreliable by nature**. Data travels through many routers and networks, and there is no guarantee that every packet will arrive safely unless someone takes responsibility for it.

TCP takes that responsibility.

## Problems TCP Is Designed to Solve

Without TCP, data transmission would face these issues:

* No guarantee that data reaches the destination
    
* Data packets may arrive in the wrong order
    
* Lost packets would never be recovered
    
* Sender wouldn’t know if the receiver is ready
    
* Duplicate data could confuse applications
    

TCP solves all of these by adding **structure, checks, and confirmations**.

## What Is the TCP 3-Way Handshake?

Before any actual data is sent, TCP first establishes a **connection** between the client and the server.

This connection setup process is called the **3-Way Handshake**.

Its purpose is simple:

* Make sure both sides are reachable
    
* Ensure both sides are ready to communicate
    
* Synchronize communication parameters
    

## 3-Way Handshake Explained Step by Step

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1769953723406/0c114725-a760-4124-b92d-4fa6fb911947.png align="center")

Think of this like starting a polite conversation.

### Step 1: SYN (Client → Server)

The client sends a **SYN** message saying:

> “Hey, I want to talk. Are you there?”

This message also contains an initial **sequence number**, which helps track data order later.

### Step 2: SYN-ACK (Server → Client)

The server replies with **SYN-ACK**, meaning:

> “Yes, I’m here and ready. I acknowledge your request.”

Here, the server:

* acknowledges the client’s SYN
    
* sends its own sequence number
    

### Step 3: ACK (Client → Server)

The client responds with an **ACK**:

> “Great, I acknowledge you too. Let’s start.”

Once this step is complete, the TCP connection is **established**.

Now real data transfer can begin.

## How Data Transfer Works in TCP

After the handshake:

* Data is broken into **segments**
    
* Each segment gets a **sequence number**
    
* The receiver sends **ACKs** confirming what was received
    
* Sender knows exactly which data arrived successfully
    

This allows TCP to keep data:

* complete
    
* ordered
    
* correct
    

## How TCP Ensures Reliability, Order, and Correctness

TCP uses several mechanisms to guarantee reliability:

### 1\. Sequence Numbers

Each data segment is numbered so the receiver can reorder data correctly.

### 2\. Acknowledgements (ACKs)

The receiver confirms which data it has received.

### 3\. Retransmission

If an ACK is not received within a certain time, TCP resends the missing data.

### 4\. Error Detection

TCP checks for corrupted data and discards invalid segments.

Because of these mechanisms, applications using TCP can trust the data they receive.

## How TCP Handles Packet Loss

If a packet is lost:

* The receiver notices a missing sequence number
    
* An expected ACK never arrives
    
* The sender retransmits the missing packet
    

This happens automatically and transparently to the user.

## How a TCP Connection Is Closed

Just like connections are opened politely, TCP also closes them gracefully.

### Connection Termination Process

1. One side sends **FIN** (Finished)
    
2. The other side responds with **ACK**
    
3. The other side sends its own **FIN**
    
4. Final **ACK** is sent
    

After this exchange, the connection is safely closed, ensuring no data is lost.

## TCP Connection Lifecycle

1. Connection establishment (3-Way Handshake)
    
2. Reliable data transfer
    
3. Graceful connection termination
    

## Why TCP Is So Important for the Web

Most internet services depend on TCP because:

* Missing data is unacceptable
    
* Order matters
    
* Accuracy is critical
    

That’s why protocols like **HTTP**, **FTP**, and **SMTP** rely on TCP underneath.

## Final Thoughts

TCP may seem complex at first, but its goal is simple:

> **Deliver data reliably, in order, and without loss.**

The 3-Way Handshake ensures a stable start, acknowledgements ensure correctness, and retransmissions ensure reliability.

Understanding TCP’s working is a huge step toward mastering how the internet really works.