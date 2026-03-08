# RabbitMQ "Hello World!" — .NET Tutorial

This project is a hands-on implementation of the [RabbitMQ Tutorial 1 — "Hello World!" (C# / .NET)](https://www.rabbitmq.com/tutorials/tutorial-one-dotnet) example.

It demonstrates the most basic form of **event-driven messaging**: one program (**Send**) publishes a message to a RabbitMQ queue, and another program (**Receive**) consumes it.

```
┌──────────┐      ┌───────────────┐      ┌───────────┐
│  Send.cs │ ───▶ │ Queue: hello  │ ───▶ │Receive.cs │
│(Producer)│      │  (RabbitMQ)   │      │(Consumer) │
└──────────┘      └───────────────┘      └───────────┘
```

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
  - [.NET SDK](#net-sdk)
  - [RabbitMQ Server](#rabbitmq-server)
- [Installing RabbitMQ](#installing-rabbitmq)
  - [macOS](#macos)
  - [Windows](#windows)
- [Running the Application](#running-the-application)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Resources](#resources)

---

## Overview

| Component | Description |
|-----------|-------------|
| **Send** | A console application that connects to RabbitMQ on `localhost`, declares a queue named `hello`, and publishes a single `"Hello World!"` message to it. |
| **Receive** | A console application that connects to the same RabbitMQ instance, declares the same `hello` queue (to ensure it exists), and listens for incoming messages, printing them to the console. |

Both projects use the **RabbitMQ.Client 7.2.1** NuGet package and the **async API** (`CreateConnectionAsync`, `CreateChannelAsync`, `BasicPublishAsync`, `BasicConsumeAsync`).

---

## Project Structure

```
EDA-practice/
├── EDA-practice.sln        # Solution file
├── Send/
│   ├── Send.cs              # Producer — publishes "Hello World!" to the queue
│   └── Send.csproj          # Project file (targets net10.0, references RabbitMQ.Client 7.2.1)
├── Receive/
│   ├── Receive.cs           # Consumer — listens for messages on the queue
│   └── Receive.csproj       # Project file (targets net10.0, references RabbitMQ.Client 7.2.1)
├── .gitignore
└── README.md
```

---

## Prerequisites

### .NET SDK

This solution targets **.NET 10.0**. You need the .NET 10 SDK (or later) installed.

| Platform | Install |
|----------|---------|
| **macOS** | Download from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) or install via Homebrew: `brew install dotnet` |
| **Windows** | Download the installer from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) |

Verify the installation:

```bash
dotnet --version
```

### RabbitMQ Server

> **RabbitMQ is an external dependency.** It is **not** included in this repository and must be installed and running separately before you start the applications.

RabbitMQ is an open-source message broker that implements the **AMQP 0-9-1** protocol (among others). Both Send and Receive connect to a RabbitMQ server running on **localhost** with the default port **5672** and default guest credentials.

RabbitMQ itself requires **Erlang/OTP** to be installed. Some installation methods bundle Erlang automatically; others require you to install it first.

---

## Installing RabbitMQ

### macOS

The easiest way is via [Homebrew](https://brew.sh/):

```bash
# Install RabbitMQ (Erlang is installed automatically as a dependency)
brew install rabbitmq

# Start the RabbitMQ server as a background service
brew services start rabbitmq
```

The RabbitMQ server will start on `localhost:5672`. The management UI is available at [http://localhost:15672](http://localhost:15672) (default credentials: `guest` / `guest`).

To stop the server:

```bash
brew services stop rabbitmq
```

### Windows

#### Option A — Installer (Recommended)

1. **Install Erlang/OTP**: Download and run the installer from [https://www.erlang.org/downloads](https://www.erlang.org/downloads). Use the latest OTP version recommended by RabbitMQ.
2. **Install RabbitMQ**: Download the installer from [https://www.rabbitmq.com/docs/install-windows](https://www.rabbitmq.com/docs/install-windows) and run it.
3. RabbitMQ registers as a **Windows service** and starts automatically.

#### Option B — Chocolatey

```powershell
choco install rabbitmq
```

#### Option C — Docker (cross-platform)

If you have Docker installed, this works on **both macOS and Windows**:

```bash
docker run -d --hostname my-rabbit --name some-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:4-management
```

This starts RabbitMQ with the management plugin enabled. Access the UI at [http://localhost:15672](http://localhost:15672) (credentials: `guest` / `guest`).

#### Verify RabbitMQ is running

```bash
# macOS / Linux
rabbitmqctl status

# Windows (from RabbitMQ sbin directory, or if it's on PATH)
rabbitmqctl.bat status
```

You should see output confirming the broker is running on port 5672.

---

## Running the Application

Open **two separate terminals** in the project root directory.

### 1. Start the Receiver (Consumer)

```bash
cd Receive
dotnet run
```

You should see:

```
 [*] Waiting for messages.
 Press [enter] to exit.
```

The consumer is now waiting for messages on the `hello` queue.

### 2. Send a Message (Producer)

In the second terminal:

```bash
cd Send
dotnet run
```

You should see:

```
 [x] Sent Hello World!
 Press [enter] to exit.
```

Switch back to the **Receiver** terminal — it should now display:

```
 [x] Received Hello World!
```

Press **Enter** in each terminal to close the applications.

---

## How It Works

### Producer (Send.cs)

1. Creates a `ConnectionFactory` pointing to `localhost`.
2. Opens an async connection and a channel.
3. Declares a queue named `hello` (durable: false, exclusive: false, autoDelete: false).
4. Encodes the string `"Hello World!"` to a UTF-8 byte array.
5. Publishes the message to the default exchange (`""`) with the routing key `"hello"` — which delivers it directly to the `hello` queue.
6. Waits for the user to press Enter before exiting.

### Consumer (Receive.cs)

1. Creates a `ConnectionFactory` pointing to `localhost`.
2. Opens an async connection and a channel.
3. Declares the same `hello` queue (this is idempotent — it ensures the queue exists).
4. Creates an `AsyncEventingBasicConsumer` and subscribes to the `ReceivedAsync` event.
5. When a message arrives, the handler decodes the body from bytes to a UTF-8 string and prints it.
6. Calls `BasicConsumeAsync` with `autoAck: true` (messages are automatically acknowledged upon delivery).
7. Waits for the user to press Enter before exiting.

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Producer** | An application that sends messages. |
| **Consumer** | An application that receives messages. |
| **Queue** | A buffer that stores messages inside RabbitMQ. Multiple producers can send to, and multiple consumers can read from, the same queue. |
| **Exchange** | Routes messages to queues. This example uses the **default exchange** (`""`), which routes messages to the queue whose name matches the routing key. |
| **AMQP 0-9-1** | The protocol used for communication between the applications and RabbitMQ. |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `RabbitMQ.Client.Exceptions.BrokerUnreachableException` | RabbitMQ is not running on localhost:5672. Start the server (see [Installing RabbitMQ](#installing-rabbitmq)). |
| `dotnet: command not found` | .NET SDK is not installed or not on your PATH. Re-install from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download). |
| Build errors about `net10.0` | You need the .NET 10 SDK. Check with `dotnet --list-sdks`. |
| Messages not appearing in Receive | Make sure both apps use the same queue name (`hello`) and both point to the same RabbitMQ instance (`localhost`). |

---

## Resources

- [RabbitMQ Tutorial 1 — "Hello World!" (.NET)](https://www.rabbitmq.com/tutorials/tutorial-one-dotnet) — the official tutorial this project is based on.
- [RabbitMQ Documentation](https://www.rabbitmq.com/docs) — comprehensive docs for RabbitMQ.
- [RabbitMQ.Client NuGet Package](https://www.nuget.org/packages/RabbitMQ.Client) — the .NET client library for RabbitMQ.
- [RabbitMQ Downloads & Installation](https://www.rabbitmq.com/docs/download) — installation guides for all platforms.
- [Docker Hub — RabbitMQ](https://hub.docker.com/_/rabbitmq) — official RabbitMQ Docker image.
