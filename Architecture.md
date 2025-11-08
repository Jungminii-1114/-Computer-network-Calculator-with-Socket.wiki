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
This project implements a custom, stateful, ASCII-code-based protocol for command/response interactions between the client and server. The design is inspired by the HTTP request/response format, separating the meaning (status code) of a response from its content (value or message).

All communication consists of single-line strings terminated by a newline character (\n), making it easy to parse using `BufferedReader.readLine()`