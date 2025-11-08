## Calculation with Socket-programming
### Socket-Based Multi-Request Calculator Server

This project implements a TCP socket server and that processes **multiple calculation requests** from a client without reconnecting each time.

The server uses a **ThreadPool** to handle multiple clients concurrently and efficiently. 

### Key Features
- TCP client-server communication
- Multi-turn calculation requests
- ThreadPool-based concurrency
- Stable client connection
- Error handling for invalid expressions

## Project Overview
### Purpose
The goal of this project is to build a calculator server using socket programming and to enhance it with **ThreadPool-based concurrency**, rather than creating a new thread per connection.
This approach improves stability, speed, and recourse management.

### Flow of the Program
1. Server starts
2. ThreadPool is initialized
3. Server waits for incoming client connections
4. Each accepted connection is submitted to the ThreadPool
5. Worker threads read client requests and return calculated results
6. Clients can send multiple expressions until they send an "exit" command

## Architecture
### Main Components
#### Server 
- Binds to a designated port
- Creates a ThreadPool
- Accepts client connections
- Delegates tasks to the ThreadPool

#### TheadPool
- Contains a blocking task queue
- Uses a fixed number of worker threads
- Each worker consumes tasks one by one
- Threads are reused to improve efficiency 

#### Client
- Connects to the server
- Sends arithmetic expressions as strings
- Receives the result from the server
- Can repeat the process multiple times

## Protocol Description