

# Concurrent Client–Server Messaging System using Multithreaded Socket Programming in C

## Overview

This project implements a multithreaded client–server chat application developed in C for Unix/Linux environments. The system enables multiple clients to connect to a centralized server and communicate with one another in real time. Each client operates in a separate terminal session, and clients are not required to run on the same machine as the server.

The application demonstrates fundamental concepts of network programming, including socket-based communication, concurrent request handling through multithreading, and session management between multiple clients.

## Prerequisites

* Unix/Linux operating system
* C compiler (e.g., GCC)
* Basic familiarity with terminal commands

## How to Run

### Server

1. Open a terminal for the server.
2. Compile and execute the server program using GCC:

```bash
gcc server.c -o server && ./server _PORT_
```

Replace `_PORT_` with the port number on which the server should listen for incoming client connections.

---

### Client

1. Open multiple terminals for clients (four terminals are used in the example).
2. Compile and run the client program using GCC:

```bash
gcc client.c -o client && ./client _SERVER-IP-ADDRESS_ _SERVER-PORT_
```

3. Replace `_SERVER-IP-ADDRESS_` with the IP address of the machine running the server and `_SERVER-PORT_` with the server’s listening port number.

Example:

```bash
gcc client.c -o client && ./client 10.10.75.20 1235
```

## Usage

The following commands are available for interacting with the server:

* `~list`
  Displays the list of currently available users.
  Example: `~list`

* `~connect_to_$userid`
  Establishes a chat session with a user identified by `$userid`.
  Example: `~connect_to_03`

* `~stop`
  Terminates the active chat session and logs off from the current conversation.
  Example: `~stop`

* `~quit`
  Disconnects the client from the server.
  Example: `~quit`

* `~my_id`
  Displays the unique user identifier assigned by the server.
  Example: `~my_id`

* `$message`
  Sends a message to the connected user. The message length must be less than 200 characters and should not contain spaces.
  Example: `hello_user_03_how_are_you`

Messages are exchanged alternately between two connected users. A user receives incoming messages only after sending a message. The server maintains logs of active user sessions, including connection establishment between users and session termination events.

## Important Notes

* Always use the `~quit` command to disconnect from the server. Failure to do so may cause the server to crash.
* If any unexpected issues occur, restart both the server and the client instances.
