## Table of Contents
- [Introduction](#introduction)
- [1. The Problem](#1-the-problem)
- [2. The Existing Architecture](#2-the-existing-architecture)
  - [2.1 Problem Details](#21-problem-details)
- [3. The Proposed Solution](#3-the-proposed-solution)
  - [3.1 Solution Details & Considerations](#31-solution-details--considerations)
    - [3.1.1 Choice: PostgreSQL Over Redis](#311-choice-postgresql-over-redis)
    - [3.1.2 Choice: PostgreSQL Over Other Databases](#312-choice-postgresql-over-other-databases)
    - [3.1.3 Consideration: WebRTC Benefits](#313-consideration-webrtc-benefits)
    - [3.1.4 Consideration: WebRTC Concerns](#314-consideration-webrtc-concerns)
    - [3.1.5 Choice: WebRTC Selective Forwarding Server Architecture](#315-choice-webrtc-selective-forwarding-server-architecture)

***
## Introduction
Up front, I want to be sure that I'm clear in my opinion that the existing system is not lacking in functionality. This document is largely my opinion on a way to do it all better. While I like to think I know what I am talking about, I am certainly not in a position to argue the merits of some of the design choices in the existing system. This proposition is motivated by a desire to improve the overall system to solve several known pain points.

## 1. The Problem
The current system is difficult to expand or add onto due to multiple design choices, resource constraints, and platform constraints. Users are also plagued by disconnects and desyncs while in Matches.\
I'd like to propose what is, frankly, an overhaul of the Backyard Sports Online ecosystem. This lays the groundwork for further expansions which will all serve to make the User experience notably more pleasant, reliable, and feature-rich.

## 2. The Existing Architecture
Below is a rough diagram of the data pipelines and components involved in the current system. I can attempt to go into more detail if necessary, but I don't believe it benefits this document to do so here.\
The important parts to note are:
* When a User moves from the Lobby to a Match, a UDP socket is opened for the lifetime of the Match. The TCP socket is not closed, but the UDP socket is reopened every Match.
* The UDP connection uses the [ENet](https://github.com/lsalzman/enet) data protocol.
* The Client is responsible for the creation and management of the TCP and UDP connections on both sides.
<img width="899" height="370" alt="image" src="https://github.com/user-attachments/assets/b418d2ab-2a4a-4bf9-8dd9-0edec2350266" />


### 2.1 Problem Details
With this overview in mind, I wanted to go into more detail on why some components are causing problems, so as to provide a more complete context for my proposed solution.\
A major complaint by Users is the not-infrequent disconnects and desyncs when in a Match. This is clearly able to be placed at the feet of the UDP socket connection for streaming Match data. The use of the ENet protocol is a great idea, allowing all the benefits of still using a raw UDP socket and gaining tracking and enforcement of packet order, timeouts, packet acknowledgement, and several other TCP features. However, either because of misconfiguration or a failure of the protocol, disconnects are still a not-uncommon issue. On top of that, inflexibility around the ENet implementation and a lack of transparency on the protocol itself make it challenging to work with this connection. I myself attempted to do so using several libraries and a partial implementation of the protocol on my own, with no luck under any circumstances beyond the exact implementation that currently exists.\
An equal problem is matchmaking, especially if we want to have serious support for the Steam versions of the Backyard Sports games.
The Lobby is hard-coded to only display four other Coaches in any given place, and adding a Coach to your friends list appears to do little more than change the background color of their avatar. This can make setting up Matches using the Client on a spectrum between "limited" and "challenging", with no inherent mechanism for random matchmaking at all.

## 3. The Proposed Solution
As before, here's an outline of the data pipelines and components of the solution I'm proposing.
<img width="1175" height="911" alt="image" src="https://github.com/user-attachments/assets/c4b709d1-6f58-44be-86a1-a02bc15f059c" />

### 3.1 Solution Details & Considerations
Without getting too deep in the weeds about the implementation, many of the details are in the attached diagram.\
For more details about the specifics of WebRTC, feel free to read more on [the WebRTC website](https://webrtc.org/) or on [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API).\
For more details on the C++ WebRTC library, Libdatachannel, check out their [website](https://libdatachannel.org/) or their [Github page](https://github.com/paullouisageneau/libdatachannel).\
For more details on the C# WebRTC library, SIPSorcery, check out their [website](https://sipsorcery-org.github.io/sipsorcery/) or their [Github page](https://github.com/sipsorcery-org/sipsorcery).\
For more details about Coturn, the suggested STUN/TURN server solution, check out their [Github page](https://github.com/coturn/coturn).


Not shown here is the plan for a separate webserver to be the new back-end for the Backyard Sports Online website (and maybe even a refactored front-end too). While I do have a design in mind for that, specifically to solve the mentioned challenges with matchmaking and the modern standardization of the features of multiplayer lobbies, it's not intended to be part of the minimum viable product from this design. However, this design was written with that and other future plans in mind, so it should seamlessly add on to this architecture when the time comes for implementation.


#### 3.1.1 Choice: PostgreSQL Over Redis
The first motivation for this choice, honestly, is familiarity. At the most basic, I'm more familiar with PostgreSQL, and while I don't generally like that as an excuse from anyone, it's the truth. That said, using one over the other isn't likely to be terribly impactful to anyone besides developers, and even then, I don't expect swapping out Redis for PostgreSQL later will be too hard. Beyond that, I also tend to prefer relational databases, especially when the data becomes more complex and clearly lends itself to such a structure. I found that one of the struggles I had when attempting initial interactions with the preexisting codebase, was that I couldn't readily determine what objects looked like because Redis stores data in key-value pairs and flexible structures. I'm much more inclined towards code clarity and verbosity, so I settled on moving to using a relational database instead.

#### 3.1.2 Choice: PostgreSQL Over Other Databases
This mostly came down to licenses and minor features. PostgreSQL, as opposed to MySQL or SQL Server, has better optimization for complex queries and sets up a system process for each connection. This does mean that there's a higher per-connection resource overhead, but if a connection causes/has an error, it's less likely to result in the whole database going down. I only expect there to ever be one or a very small number of direct database connections at any one point in time, with lots of read and write operations, so PostgreSQL's query optimizer and Multi-Version Concurrency Control (MVCC) providing better read-write performance were of greater significance anyway.\
The most important factor was licensing. PostgreSQL is open-source with pretty much a free-use license for any purpose. SQL Server is owned and licensed by Microsoft, and MySQL similarly by Oracle, with both having more restrictive licenses and costs as a result. I did briefly consider SQLite, but determined that for anything beyond testing or active development, it was unlikely to scale over time in the way the project would need. I did not consider any non-relational or NoSQL databases like MongoDB, partly because the data structures lend themselves much better to relational databases.

#### 3.1.3 Consideration: WebRTC Benefits
WebRTC brings may benefits on its own to the network connection. It's built on a UDP socket, has connection and packet acknowledgement (and retry), and can be configured to send ordered packets, so it's able to keep feature parity with the existing ENet-based netcode. On top of that, WebRTC enforces built-in, mandatory data stream encryption using DTLS (Datagram Transport Layer Security) and SRTP (Secure Real-time Transport Protocol). WebRTC comes with mechanisms for connection state monitoring, which allows for reactions to disconnects by the server or Client(s). For Clients with lower-bandwidth or poor quality connections, part of WebRTC's connection handshake ("negotiation") involves each peer meeting the other at the connection type and strength they both can handle, allowing for greater consistency in the connections. This is primarily relevant for WebRTC use cases which involve audio and video streaming, but I don't see why this wouldn't still provide some benefit for pure data streams too.

#### 3.1.4 Consideration: WebRTC Concerns
WebRTC does come with a degree of extra overhead, primarily in the form of the necessity to additionally host STUN and TURN servers for connections, as opposed to the direct UDP connections for the existing system. This overhead is limited to purely a resource addition (instead of also taking development time) by suggesting the use of Coturn, a popular, third-party, self-hostable combined STUN and TURN server.\
I'm admittedly not sure where it might be consequential, but it should not be ignored that WebRTC effectively balloons the required socket connections on a device from two (one each for the TCP Lobby and UDP Match Session servers) to four, with one persistent UDP connection to the Central Relay Server and several short-term connections to the STUN server (UDP), TURN server (UDP with TCP fallback), and Signaling Server (TCP WebSocket). There should not be more than two socket connections active at a time, but it is part of the overhead for WebRTC.\
WebRTC does also bring additional complexity to both the codebase and design. WebRTC has a lot of asynchronous, parallel, and event-based operations, making it challenging to articulate properly (and sometimes validate or debug) some parts of the protocol. Some features, like the initial connection handshake, are inherently more complex than the current ENet UDP connection requires, and that complexity is frequently passed on to the implementation code. On the other hand, I'd argue the code complexity introduced by WebRTC can be largely mitigated by familiarity with WebRTC in general. The implementation isn't likely to be anything terribly different than what is basically boilerplate examples for WebRTC.\
The implementation of the WebRTC netcode will also break compatibility with Clients which may still be using the ENet UDP netcode, and there is a risk that the chosen WebRTC C++ library may prove to be incompatible with some software platforms, particularly some of the more exotic platforms which ScummVM currently supports. I would expect all PC platforms to remain in support using the WebRTC library, as well as mobile devices most likely. Unfortunately, I cannot make any promises without owning more platforms myself to test with.

#### 3.1.5 Choice: WebRTC Selective Forwarding Server Architecture
There are three common architectures for implementing a multi-user WebRTC connection: direct peer-to-peer (P2P), generally still via a Signaling Server for the connection negotiation, using a Multipoint Control Unit (MCU), or using a Selective Forwarding Unit (SFU). Direct P2P is the simplest, as there's not much more than the Signaling Server and the basic WebRTC connection code to implement. However, each peer must make a connection to every other peer and manage their own traffic to those other peers. This implementation leads to a much higher client-side code overhead and swiftly runs into device/network bandwidth limitations as more peers connect to each other, effectively creating a mesh network between devices.\
The MCU approach is a relatively standard hub-and-spoke server model, where each peer initiates a connection to a central server. In this case, all data is relayed to all parties with no distinction, making the MCU architecture more effective for video conferencing or media streaming applications.\
The SFU architecture is similar to the MCU, but with the additional capability to distinguish senders and receivers, relaying data only to specific peers. Both the MCU and SFU architecture see a benefit to scalability over the P2P design, as all Clients no longer need to implement logic for data relay, there is only one connection for any given Client to send data to multiple others, and the resource cost for data processing (generally when video transcoding is involved, so not exactly our use case) is also deferred to the server instead of Client hardware.\
The poor scalability in terms of resources and the Client-side complexity of an effective P2P architecture removed it from consideration early on. The need to distinguish peers from one another settled the decision on implementing the SFU design.
