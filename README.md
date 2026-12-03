<div align="center">

# 💬 Chatterbox Elite

### A Full-Stack Real-Time Chat Application

**Real-time messaging with rooms, direct messages, voice and image sharing, message reactions, and persistent chat history.**

Developed as part of the **Infosys Springboard Virtual Internship – Python Technology Stack | 2026**.

</div>

---

## 📌 Overview

Chatterbox Elite is a self-hosted, real-time messaging application built using **Python, FastAPI, WebSockets, SQLite, HTML, CSS, and Vanilla JavaScript**.

The application enables multiple users to communicate simultaneously across named chat rooms. It supports text, image, and voice messages, along with features commonly found in modern messaging platforms, including authentication, persistent message history, read receipts, typing indicators, threaded replies, reactions, message editing, pinned messages, and online-user presence.

The project was developed from scratch as part of the **Infosys Springboard Virtual Internship**, with an emphasis on understanding full-stack application development, real-time communication, backend event handling, browser APIs, and data persistence.

## 🎯 Problem Statement

The internship challenge was to build a real-time chat application comparable in core functionality to applications such as WhatsApp or Slack, while keeping the system self-hosted on a local machine.

The project objectives were to:

- Enable two or more users to communicate in real time without refreshing the page.
- Support a self-hosted architecture without cloud services or third-party APIs.
- Build a professional, feature-rich interface rather than a basic chat prototype.
- Implement both the browser frontend and Python backend from scratch.
- Persist messages so that chat history remains available after server restarts and user reconnections.

## ✨ Key Features

Chatterbox Elite implements a broad set of messaging, collaboration, usability, and backend reliability features.

### 💬 Messaging and Collaboration

| Feature | Description |
|---|---|
| Real-time text messaging | Exchange messages instantly through WebSocket connections. |
| Chat rooms | Communicate in separate named rooms. |
| Direct messaging | Open private conversations using dedicated DM room names. |
| Image sharing | Share images with preview before sending. |
| Voice messages | Record and send voice messages directly from the browser. |
| Message reactions | React to messages with emoji reactions. |
| Threaded replies | Reply to a specific message with a quoted reference. |
| Message editing | Edit previously sent messages. |
| Message deletion | Delete messages for everyone; delete-for-me is handled locally in the client. |
| Pinned messages | Pin an important message within a room. |
| Message forwarding | Pre-fill the message composer with selected message text. |

### 🟢 Presence and Interaction

| Feature | Description |
|---|---|
| Online users | View users currently connected to a room. |
| Typing indicator | See when another participant is typing. |
| Read receipts | Display message-read indicators. |
| Connection status | Show whether the WebSocket connection is active. |
| Automatic reconnection | Retry disconnected WebSocket sessions using exponential backoff. |
| Message history replay | Load recent room history when a user reconnects. |

### 🔔 Productivity and User Experience

| Feature | Description |
|---|---|
| Message search | Search and highlight matching messages in the current chat view. |
| Persistent history | Store messages in SQLite so they survive server restarts. |
| Desktop notifications | Show browser notifications when the tab is not focused, subject to permission. |
| Notification sound | Generate a notification beep using the Web Audio API. |
| Unread tab indicator | Update the browser tab title with the unread-message count. |
| Dark and light themes | Switch themes using CSS custom properties. |
| Emoji drawer | Select from a built-in grid of 40 emojis. |
| Message timestamps | Display message time and date separators. |
| Message grouping | Group consecutive messages from the same sender. |
| Copy message | Copy message text using the Clipboard API. |
| Image preview | Preview an image before sending it. |

### 🛡️ Backend Reliability

- Password-based account authentication.
- Sliding-window message rate limiting.
- Message deduplication to reduce duplicate processing after reconnects.
- Server-side file-size validation before image or voice payloads are persisted or broadcast.
- SQLite persistence for users, messages, reactions, and pinned messages.

## 🏗️ System Architecture

Chatterbox Elite follows a **client-server architecture** with two communication channels: REST over HTTP for initial page delivery and authentication, and WebSockets for real-time events.

```text
                    Browser Client
                          |
                 +--------+--------+
                 |                 |
             HTTP / REST       WebSocket
                 |                 |
          +------+-------+    +----+----------------+
          |              |    |                     |
      Serve UI       /api/auth  /ws/{username}/{room}
          |              |    |
          +--------------+    |
                              |
                       FastAPI Backend
                              |
                 +------------+------------+
                 |                         |
             Event Router              WebSocket Hub
                 |                         |
          +------+------+             Room Broadcast
          |      |      |                  |
        Chat   Image  Voice           Connected Clients
          |      |      |
          +------+------+
                 |
             SQLite DB
                 |
       +---------+----------+
       |         |          |
     Users    Messages   Reactions
                           |
                         Pinned
```

### 1. HTTP / REST Layer

The HTTP layer is responsible for:
- Serving the single-page frontend when a user opens the application.
- Handling the `/api/auth` endpoint to validate credentials before a WebSocket connection is established.

### 2. WebSocket Layer

After successful authentication, the browser opens a persistent WebSocket connection at:

```text
/ws/{username}/{room}
```

The connection carries real-time events such as:
- Text, image, and voice messages.
- Typing indicators and read receipts.
- Message edits, deletions, reactions, and pins.
- Online-user and room updates.

This avoids repeated HTTP polling and enables bidirectional communication between the client and server.

### 3. Database Layer

SQLite provides local persistence without requiring a separate database server.

The documented schema includes tables for:
- `users` – usernames and password hashes.
- `messages` – room, sender, message type, content, timestamps, edit/delete state, and reply metadata.
- `reactions` – message reactions by user.
- `pinned` – pinned message information by room.

An index on `(room, timestamp)` supports room-specific message-history retrieval.

## 🔄 Real-Time Message Flow

```text
User writes a message
        |
        v
Frontend creates message payload
        |
        v
WebSocket sends JSON event
        |
        v
FastAPI WebSocket handler
        |
        v
Validate rate limit and message ID
        |
        v
Persist message in SQLite
        |
        v
Broadcast to connected users in the room
        |
        v
Each browser receives the event
        |
        v
Frontend renders the message
```

### WebSocket Event Protocol

| Event | Direction | Persisted? | Purpose |
|---|---|---|---|
| `chat` | Client → Server → Clients | Yes | Send a text message. |
| `image` | Client → Server → Clients | Yes | Share an image. |
| `voice` | Client → Server → Clients | Yes | Share a voice message. |
| `delete_msg` | Client → Server → Clients | Yes | Soft-delete a message for everyone. |
| `edit_msg` | Client → Server → Clients | Yes | Update message text. |
| `react` | Client → Server → Clients | Yes | Toggle an emoji reaction. |
| `pin_message` | Client → Server → Clients | Yes | Pin a message in a room. |
| `read_receipt` | Client → Server → Clients | No | Notify participants that a message was read. |
| `typing` / `stop_typing` | Client → Server → Clients | No | Update typing status. |
| `history` | Server → Client | — | Replay recent room messages on connection. |
| `users_update` | Server → Client | — | Share the current online-user list. |
| `pinned_message` | Server → Client | — | Send the room's pinned message. |
| `rate_limit` | Server → Client | — | Notify a sender that the rate limit was reached. |
| `error` | Server → Client | — | Report validation or file-size errors. |

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | HTML5 | Application structure and interface. |
| Styling | CSS3 | Layout, themes, and responsive UI styling. |
| Client-side logic | Vanilla JavaScript | DOM updates, event handling, and WebSocket communication. |
| Backend | Python | Server-side application logic. |
| Web framework | FastAPI | HTTP endpoints and WebSocket handling. |
| ASGI server | Uvicorn | Runs the FastAPI application. |
| Real-time transport | WebSocket (RFC 6455) | Bidirectional communication. |
| Database | SQLite 3 | Local persistence for users and chat data. |
| Voice recording | MediaRecorder API | Records browser audio as `audio/webm`. |
| Audio playback | Web Audio API / browser audio | Notification sound and voice-message playback. |
| Browser notifications | Notification API | Desktop notifications. |
| Image handling | FileReader API | Converts selected images to Base64 for transmission. |
| Clipboard | Clipboard API | Copies message text. |

## 🧩 Technology Choices

- **FastAPI:** Its asynchronous programming model and native WebSocket support make it suitable for handling multiple concurrent connections without adding a separate WebSocket framework.
- **Vanilla JavaScript:** Keeps the frontend lightweight and avoids a framework or build-step dependency, while demonstrating direct use of the DOM and browser APIs.
- **SQLite:** Provides a simple embedded database for a self-hosted, single-server application without requiring a separately managed database service.
- **WebSockets:** Provide full-duplex communication, allowing the server to push messages and events to connected clients without repeated polling.

## 📂 Project Structure

The project is documented as a compact two-file application:

```text
Chatterbox-Project-Infosys/
│
├── index.html     # Complete frontend: HTML, CSS, and Vanilla JavaScript
├── main.py        # FastAPI backend, WebSocket hub, authentication,
│                  # SQLite persistence, validation, and event routing
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.9 or later
- A modern web browser
- `pip` for installing Python dependencies

### 1. Clone the repository

```bash
git clone https://github.com/Sakethram14/Chatterbox-Project-Infosys.git
cd Chatterbox-Project-Infosys
```

### 2. Install dependencies

The backend uses FastAPI and Uvicorn. Install them with:

```bash
pip install fastapi uvicorn
```

If the repository contains a `requirements.txt`, use it instead:

```bash
pip install -r requirements.txt
```

### 3. Start the application

The interview document describes the application as a self-hosted Python application. If `main.py` exposes the FastAPI app as `app`, start it with:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

### 4. Open the application

Visit:

```text
http://127.0.0.1:8000
```

> **Note:** Confirm the exact ASGI application variable and startup command in `main.py`. If the repository uses a direct `python main.py` entry point, follow that implementation instead.

## 🔐 Security Implementation

The project includes several security and reliability measures.

| Mechanism | Current implementation |
|---|---|
| Password storage | SHA-256 password hashing; passwords are not stored in plain text. |
| Authentication gate | `/api/auth` must succeed before the client opens a WebSocket. |
| Rate limiting | Sliding window of 15 messages per 10 seconds per username. |
| File-size validation | Server checks Base64 payload length against a 3,000,000-character limit before persistence or broadcast. |
| Message deduplication | In-memory `seen_ids` set and SQLite primary key on `msg_id`. |

### Production Hardening

The reference document explicitly identifies the following as future production improvements, not completed features:

- HTTPS/WSS using TLS.
- Signed JWTs for WebSocket authentication.
- bcrypt password hashing with salt.
- Input sanitization to mitigate cross-site scripting (XSS).
- Restrictive CORS origin configuration.
- Persistent rate limiting, for example using Redis.

**Security note:** SHA-256 alone is not an appropriate password-storage scheme for a production authentication system. The project document acknowledges that bcrypt with a salt would be a stronger production choice. The application should be treated as a learning and internship project, not as a hardened public messaging service.

## 🧠 Challenges and Learnings

### Message Ordering During Reconnection
Reconnecting clients can receive messages again as part of history replay. The implementation combines message-ID deduplication on the backend with clearing the chat view before replaying history on the frontend to reduce duplicates.

### Image Transmission Size
Base64 encoding increases payload size. The application uses server-side payload-size validation and a client-side image preview so users can cancel before sending.

### WebSocket Reliability
The frontend uses exponential backoff for reconnection attempts, with retry intervals increasing from 1 second up to 30 seconds. This helps the client recover from temporary server or network interruptions.

### Key Technical Learnings

- Designing WebSocket event schemas is an important part of API design.
- Message deduplication requires coordination between transport handling and database constraints.
- SQLite can be a practical choice for local, single-server applications.
- CSS custom properties simplify theme switching.
- Browser APIs can provide recording, notifications, clipboard access, and audio feedback without additional frontend libraries.

## 🚀 Future Scope

The reference document identifies these possible enhancements:

| Enhancement | Description |
|---|---|
| End-to-end encryption | Use client-side encryption with key exchange through the Web Crypto API. |
| PostgreSQL migration | Support multi-server or larger-scale deployments with connection pooling. |
| JWT authentication | Add expiring access tokens, logout, and token refresh. |
| WebRTC voice/video calls | Extend voice messages into live peer-to-peer calls. |
| Docker deployment | Add Dockerfile and Docker Compose for simplified deployment. |
| PWA / mobile support | Add a service worker and web app manifest to make the application installable. |

## 🎓 Internship Context

Chatterbox Elite was developed as part of the **Infosys Springboard Virtual Internship – Python Technology Stack, 2024**.

The project demonstrates practical application of:
- Python backend development with FastAPI.
- Real-time client-server communication using WebSockets.
- Relational data persistence with SQLite.
- Frontend development using HTML, CSS, and Vanilla JavaScript.
- Authentication, validation, and rate-limiting concepts.
- Browser APIs for audio, notifications, file handling, and clipboard interaction.

## 🔗 Repository

**GitHub:** [Chatterbox-Project-Infosys](https://github.com/Sakethram14/Chatterbox-Project-Infosys)

---

<div align="center">

**Chatterbox Elite — Real-time conversations, built from the ground up.**

</div>
