# Simple C# WebSocket Application

A lightweight WebSocket application built with ASP.NET Core and a modern, responsive web client.

## Features

- **Real-time Echo**: The server echoes back any message received from the client.
- **Premium UI**: A sleek, dark-themed interface built with vanilla HTML/CSS.
- **Auto-reconnect**: The client automatically attempts to reconnect if the connection is lost.
- **Cross-platform**: Runs on Windows, Linux, and macOS.

## Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download) or later.

## Getting Started

1. **Clone or navigate to the directory**:
   ```bash
   cd simpleWebSocket
   ```

2. **Run the application**:
   ```bash
   dotnet run --urls http://localhost:5225
   ```

3. **Open the client**:
   Open your browser and navigate to:
   `http://localhost:5225`

## How it Works

### Server-side (`Program.cs`)
The server uses the `Microsoft.AspNetCore.WebSockets` middleware to upgrade HTTP requests to WebSocket connections. It handles the `/ws` path and maintains a loop to receive and send messages until the socket is closed.

### Client-side (`wwwroot/index.html`)
The client uses the native browser `WebSocket` API. It handles connection states (Connected/Disconnected) and updates the UI in real-time.

## Project Structure

```text
.
├── Program.cs             # Server entry point and WebSocket logic
├── SimpleWebSocketApp.csproj # Project configuration
├── wwwroot/
│   └── index.html         # Web client interface
└── README.md              # This guide
```

## License
MIT
