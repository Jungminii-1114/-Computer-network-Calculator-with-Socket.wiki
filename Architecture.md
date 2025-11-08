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

All communication consists of single-line strings terminated by a newline character (`\n`), making it easy to parse using `BufferedReader.readLine()` and `PrintWriter.println()`.

The `|` (pipe) character is used as a delimiter to structure the server's response. 

### Client-Side Connection Protocol
Before any socket communication begins, the client must determine the server's address.
1. The client program attempts to find and read a configuration file named `server_info.dat` in its root directory.
2. if `server_info.dat` is found : 
- It reads the first line as the `serverIP`.
- It reads the second line as the `nPort`.
3. if `server_info.dat` is not found:
- The client uses default values : `serverIP = "localhost"` and `nPort=3456`.

### Client-to-Server Protocol (REQUEST)
The client sends two types of messages to the server.
1. **Arithmetic Expression (Calculation Request)**
- **Format** : `[Number1] [Operator] [Number2]
- **Description** : A string containing two integers and one operator, separated by spaces.
- **Examples** : 
  - `10 + 20`
  - `25 / 0`

2. **Session Termination (Exit Command) **
- **Format** : `exit`
- **Description** : A special command that signals to the server that this specific client is finished and wishes to disconnect.


### Client-to-Server Protocol (RESPONSE)
This protocol fulfills the requirement to define "response types" (for answers) and "semantic error types" (for errors).

1. **Success Response (Answer)**
This format is used when the calculation is valid and successful.
- Format : `OK|[Values]`
- Example : `OK|30`
- Description : 
  - `OK` : A Response Type Code indicating a successful operation (analogous to an HTTP 200 OK).
  - `[Value]` : A field containing the ASCII string representation of the calculated answer.

2. **Error Response (Error Message)**
This format is used for any failed request, including invalid expressions or calculation errors.
- Format `ERR|[ErrorType]|[ErrorMessage]
- Description : 
  - `ERR` : A Response Type Code indicating a failure (analogous to an HTTP 4xx/5xx status).
  - `[ErrorType] : A machine-readable Semantic Error Type
  - `[ErrorMessage] :  A human-readable Meaning (e.g., "divided by zero") to be displayed to the user.

- Defined Error Types : 
  - `ERR|DIV_BY_ZERO|divided by zero`
  - `ERR|INVALID_ARGS|too many arguments`
  - `ERR|INVALID_FORMAT|Invalid number format or missing arguments`
  - `ERR|UNKNOWN_OP|Invalid operation`