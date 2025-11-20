# Architecture Document: WebSocket CLI Executor

## 1. System Overview

The **WebSocket CLI Executor** is a lightweight, command-line interface tool written in TypeScript. Its primary purpose is to act as a secure bridge between a remote orchestration server and the local machine's operating system. It maintains a persistent WebSocket connection to a control server, listens for execution instructions, spawns local child processes, and streams the results (stdout, stderr, exit codes) back to the server in real-time.

### High-Level Architecture

```mermaid
graph TD
    subgraph Remote Infrastructure
        Server[Control Server]
    end

    subgraph Local Environment
        CLI[CLI Application]
        Config[Configuration / Env]
        LocalOS[Local Operating System]
    end

    Server <==>|WSS (JSON Payloads)| CLI
    CLI <-->|Read| Config
    CLI -->|Spawn Process| LocalOS
    LocalOS -->|Stream stdout/stderr| CLI
```

---

## 2. Component Design

The application is structured around four core components following a modular architecture to ensure separation of concerns.

### 2.1. CLI Entry Point (`src/index.ts`)
- **Responsibility**: Bootstrapping the application.
- **Functionality**:
  - Parses command-line arguments (using libraries like `commander` or `yargs`).
  - Loads and validates environment variables (using `dotenv` and `zod`).
  - Initializes the Logger.
  - Instantiates the `WebSocketClient` and starts the connection loop.
  - Handles graceful shutdowns (SIGINT, SIGTERM).

### 2.2. WebSocket Client (`src/network/ws-client.ts`)
- **Responsibility**: Managing the persistent connection.
- **Functionality**:
  - Establishes a connection using a robust library (e.g., `ws`).
  - Implements **Heartbeat/Ping-Pong** mechanisms to detect dead connections.
  - Implements **Exponential Backoff** for reconnection strategies.
  - Authenticates via an initial handshake (e.g., Bearer token or API Key).
  - Routes incoming raw messages to the `CommandDispatcher`.

### 2.3. Command Dispatcher (`src/core/dispatcher.ts`)
- **Responsibility**: Protocol parsing and routing.
- **Functionality**:
  - Validates incoming JSON payloads against a schema (Zod).
  - Determines if the requested command is permitted (Security Check).
  - Routes valid requests to the `ProcessManager`.
  - Formats outgoing responses (success, error, stream data) to be sent back via the `WebSocketClient`.

### 2.4. Process Manager (`src/core/process-manager.ts`)
- **Responsibility**: Spawning and managing local executables.
- **Functionality**:
  - Uses Node.js `child_process.spawn` for streaming capabilities.
  - **Stream Handling**: Attaches listeners to `stdout` and `stderr` of the child process.
  - **Lifecycle Management**: Tracks PIDs and handles process exit codes.
  - **Concurrency Control**: Optionally limits the number of concurrent processes.
  - **Timeout Management**: Kills processes that exceed a defined execution time window.

---

## 3. Data Flow

### 3.1. Inbound (Command Execution)
1.  **Receive**: `WebSocketClient` receives a JSON payload: `{ "type": "EXEC", "id": "123", "cmd": "docker", "args": ["ps"] }`.
2.  **Validate**: `CommandDispatcher` validates the schema and checks the **Command Allowlist**.
3.  **Spawn**: `ProcessManager` spawns the command `docker` with args `["ps"]`.

### 3.2. Outbound (Streaming Results)
1.  **Capture**: The spawned process emits a chunk of data to `stdout`.
2.  **Wrap**: `ProcessManager` captures the buffer and converts it to a string (or keeps as buffer).
3.  **Emit**: `ProcessManager` emits an internal event with the data.
4.  **Send**: `WebSocketClient` sends a JSON payload: `{ "type": "LOG", "requestId": "123", "stream": "stdout", "payload": "CONTAINER ID..." }`.

### 3.3. Completion
1.  **Exit**: The child process exits with code `0`.
2.  **Notify**: `WebSocketClient` sends final payload: `{ "type": "FINISH", "requestId": "123", "exitCode": 0 }`.

---

## 4. Security Considerations

Since this tool allows remote execution of local code, security is the highest priority.

### 4.1. Command Allowlist (Strict Mode)
- **Risk**: Arbitrary Code Execution (RCE).
- **Mitigation**: The CLI **MUST NOT** execute arbitrary strings sent from the server.
- **Implementation**:
  - Maintain a `allowed-commands.json` or strict configuration object.
  - Only allow specific executables (e.g., `["git", "docker", "npm"]`).
  - **Input Sanitization**: Strictly validate arguments to prevent shell injection (e.g., preventing `; rm -rf /`). Avoid using `shell: true` in `spawn` unless absolutely necessary and strictly sanitized.

### 4.2. Authentication & Authorization
- **Risk**: Unauthorized servers controlling the client.
- **Mitigation**:
  - **Token-based Auth**: The CLI must present a high-entropy secret/token in the WebSocket handshake headers.
  - **TLS/SSL**: Communication must occur over `wss://` to prevent Man-in-the-Middle attacks.

### 4.3. Resource Limits
- **Risk**: Denial of Service (DoS) via resource exhaustion.
- **Mitigation**:
  - **Timeouts**: Every spawned process must have a hard timeout (e.g., 30 seconds).
  - **Rate Limiting**: The client should throttle outgoing messages if the process is too chatty.

---

## 5. Software Development Best Practices

### 5.1. Project Structure
Standard TypeScript CLI structure:

```text
/
├── src/
│   ├── bin/           # Entry point (cli.ts)
│   ├── config/        # Configuration loading & validation
│   ├── core/          # Business logic (ProcessManager, Dispatcher)
│   ├── network/       # WebSocket communication logic
│   ├── types/         # Shared TypeScript interfaces/types
│   └── utils/         # Helper functions (Logger, formatting)
├── tests/             # Jest/Vitest tests
├── package.json
├── tsconfig.json
└── .env.example
```

### 5.2. Error Handling & Logging
- **Structured Logging**: Use a library like `winston` or `pino` to output JSON logs.
- **Global Error Trap**: Catch unhandled promise rejections and uncaught exceptions to prevent silent crashes, logging them before a graceful exit.
- **Contextual Errors**: Error objects should include the `requestId` to trace failures back to specific server commands.

### 5.3. Testing Strategy
- **Unit Tests**:
  - Test `CommandDispatcher` routing logic.
  - Test `Config` validation (Zod schemas).
- **Integration Tests**:
  - Mock the WebSocket server to test connection/reconnection logic.
  - Test `ProcessManager` by spawning harmless commands (e.g., `echo`, `ls`) and verifying output capture.

### 5.4. Type Safety & Configuration
- **Strict Mode**: `tsconfig.json` should have `"strict": true`.
- **Runtime Validation**: Use **Zod** to validate:
  - Environment variables on startup.
  - Incoming WebSocket JSON payloads.
- **Shared Types**: Define protocol types (Request/Response shapes) in a shared file to ensure consistency.

### 5.5. Async/Await Patterns
- Use `async/await` for all asynchronous operations (connection handshakes, file I/O).
- For `child_process`, wrap event-based streams in Promises only when waiting for final completion, but use event emitters for real-time streaming to avoid buffering large outputs in memory.
