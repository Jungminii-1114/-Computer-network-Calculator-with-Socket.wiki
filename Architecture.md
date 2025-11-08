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