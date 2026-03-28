# AICORD Software Engineering Specification

## 1. System Architecture
AICORD follows a classic client-server architecture with real-time bidirectional communication.

### 1.1 Components
- **Frontend:** React (SPA) with TypeScript. State management via React Context or a lightweight library (Zustand).
- **Backend:** Node.js with Express. Handling RESTful APIs and WebSocket orchestration.
- **Real-time Layer:** Socket.io for persistent connections, event-based messaging, and presence.
- **Primary Database:** PostgreSQL (managed via Prisma or Drizzle ORM) for persistent storage of users, servers, channels, and message history.
- **Cache/Session:** Redis for presence tracking (online status) and short-term message caching for AI context.
- **AI Gateway:** A dedicated service/module to interface with LLM providers (OpenAI/Anthropic), handling rate limiting, prompt templates, and context windowing.

---

## 2. Data Models (PostgreSQL)

### 2.1 User
- `id`: UUID (PK)
- `username`: String (Unique)
- `email`: String (Unique)
- `password_hash`: String
- `avatar_url`: String (Nullable)
- `status`: Enum (online, idle, dnd, offline)
- `created_at`: Timestamp

### 2.2 Server
- `id`: UUID (PK)
- `name`: String
- `owner_id`: UUID (FK -> User)
- `icon_url`: String (Nullable)

### 2.3 Channel
- `id`: UUID (PK)
- `server_id`: UUID (FK -> Server)
- `name`: String
- `type`: Enum (text, voice)
- `topic`: String (Nullable)

### 2.4 Message
- `id`: UUID (PK)
- `channel_id`: UUID (FK -> Channel)
- `author_id`: UUID (FK -> User)
- `content`: Text
- `is_ai`: Boolean (Default: false)
- `created_at`: Timestamp

---

## 3. API Endpoints (REST)

### 3.1 Authentication
- `POST /api/auth/register`: Create a new account.
- `POST /api/auth/login`: Authenticate and return JWT.
- `GET /api/auth/me`: Get current user session.

### 3.2 Servers & Channels
- `POST /api/servers`: Create a server.
- `GET /api/servers/:id`: Get server details including channels.
- `POST /api/servers/:id/channels`: Create a new channel.

### 3.3 Messaging & History
- `GET /api/channels/:id/messages`: Paginated message history.
- `POST /api/ai/summarize`: Trigger summarization for a specific channel range.

---

## 4. Real-time Events (Socket.io)

### 4.1 Client -> Server
- `join_server(serverId)`: Join the room for a server.
- `send_message({channelId, content})`: Dispatch a new message.
- `typing_start(channelId)`: Notify others user is typing.

### 4.2 Server -> Client
- `new_message(messageObj)`: Broadcast message to channel members.
- `user_status_change({userId, status})`: Update presence.
- `ai_thinking(channelId)`: Signal that an AI agent is processing a response.

---

## 5. AI Integration Logic

### 5.1 Smart Summarization Workflow
1. Client sends `last_read_timestamp`.
2. Backend fetches messages from `last_read_timestamp` to `now` (max 50 messages).
3. Messages are formatted into a prompt: "Summarize the following chat transcript..."
4. LLM response is streamed or sent back to the client as a special UI element.

### 5.2 Intelligent Moderation
1. Every message sent via Socket.io is passed through an internal `ModerationPipeline`.
2. Pipeline calls LLM/Moderation API.
3. If flagged as high-risk:
   - Message is blocked or shadow-banned.
   - User receives a system notification.
   - Admin logs are updated.

### 5.3 Channel Assistants
1. Backend listens for messages containing `@Assistant`.
2. Recent channel context (last 15 messages) is gathered.
3. System prompt: "You are an AI assistant in an AICORD channel. Context: [Context]. Question: [User Message]."
4. AI response is emitted back to the channel with `is_ai: true`.

---

## 6. Security Implementation
- **JWT Authentication:** Tokens stored in HttpOnly cookies to prevent XSS.
- **CORS:** Strict origin checking for the frontend domain.
- **Rate Limiting:** Implemented on all API endpoints and Socket events to prevent DOS and AI credit exhaustion.
- **Input Sanitization:** All message content sanitized before storage/broadcast to prevent XSS.
