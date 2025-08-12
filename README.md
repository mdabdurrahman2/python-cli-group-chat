# Python CLI Group Chat

A command-line based group chat application built with Python. This project demonstrates the use of sockets for network communication and threading to handle multiple clients concurrently in a real-time chat environment.

## Overview

This application implements a classic **client-server architecture** where a central server script manages all connections and messages. Multiple client scripts can connect to this server to join a shared chat room. The use of threading is crucial, allowing the server to handle simultaneous connections and enabling clients to send and receive messages without blocking, creating a seamless and responsive user experience.

-----

## Key Features

  * **Multi-User Chat Room:** Allows numerous clients to connect and communicate in a single, shared environment.
  * **Real-Time Communication:** Messages are broadcast instantly to all active participants.
  * **Concurrent Operations:** Leverages the `threading` module to manage multiple clients on the server and non-blocking I/O on the client side.
  * **Dynamic User Nicknames:** Users are prompted to choose a unique nickname before joining the chat.
  * **Connection Status Notifications:** The chat room is automatically notified when a user joins or leaves.
  * **Graceful Disconnection:** The server cleanly handles both normal and unexpected client exits, preventing crashes.

-----

## How It Works

The system is composed of two main components: `server.py` and `client.py`.

### **Server (`server.py`)**

1.  **Initialization**: The server binds to a specific IP address and port and listens for incoming TCP connections.
2.  **Client Acceptance**: When a new client connects, the server accepts the connection and prompts them for a nickname.
3.  **Dedicated Thread**: A new thread is spawned for each connected client to handle all communications from that specific user. This allows the server to manage many clients at once.
4.  **Message Broadcasting**: When the server receives a message from a client, it immediately broadcasts that message to every other client in the chat room.

### **Client (`client.py`)**

1.  **Connection**: The client script prompts the user for a nickname and then establishes a connection with the server.
2.  **Dual Threads**: To ensure the user can type and receive messages simultaneously, the client starts two threads:
      * **Sending Thread**: Waits for the user to type a message and sends it to the server.
      * **Receiving Thread**: Constantly listens for incoming messages from the server and prints them to the console.

-----

## Technologies Used

  * **Python 3**
  * **`socket` Module**: For low-level network communication using TCP/IP sockets.
  * **`threading` Module**: For enabling concurrency and managing simultaneous operations.

-----

## How to Run

Follow these steps to get the chat application running.

### **Prerequisites**

  * Python 3 installed on your system.

### **Instructions**

1.  **Clone the Repository**

    ```bash
    git clone https://github.com/your-username/your-repository-name.git
    cd your-repository-name
    ```

2.  **Start the Server**
    Open a terminal or command prompt and run the `server.py` script. The server will start and wait for incoming connections.

    ```bash
    python server.py
    ```

    You should see the message: `Server is listening..........`

3.  **Run the Clients**
    Open a **new, separate terminal** for each user you want to add to the chat. In each new terminal, run the `client.py` script.

    ```bash
    python client.py
    ```

    You will be prompted to enter a nickname. After you do, you'll be connected to the chat. Repeat this step to have multiple users join and chat with each other.