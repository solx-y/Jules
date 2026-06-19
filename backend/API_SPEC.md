# NeoCode API Specification

## Base URL
- Development: `http://localhost:3000/api`
- Production: `https://your-backend-render-url.com/api`

## Authentication
All protected routes require a Bearer token in the `Authorization` header.
`Authorization: Bearer <firebase_id_token>`

---

## REST Endpoints

### Auth
- `GET /auth/me`: Get current user profile and plan status.
- `POST /auth/sync`: Sync Firebase user with backend DB (called on first login).

### AI Models
- `GET /models`: List all available models (filtered for current user plan).
- `GET /models/:id`: Get model details (Admin only).

### Sessions
- `GET /sessions`: List user chat sessions.
- `POST /sessions`: Create a new session.
- `GET /sessions/:id`: Get session details with messages.
- `PATCH /sessions/:id`: Rename session.
- `DELETE /sessions/:id`: Delete session.

### File System
- `GET /files`: Get file tree for current user.
- `GET /files/:id`: Get file content.
- `POST /files`: Create file or folder.
- `PATCH /files/:id`: Rename or move file/folder.
- `PUT /files/:id`: Update file content.
- `DELETE /files/:id`: Delete file or folder.

### Admin
- `GET /admin/users`: List all users.
- `PATCH /admin/users/:id/plan`: Upgrade/downgrade user plan.
- `PATCH /admin/users/:id/status`: Ban/unban user.
- `POST /admin/models`: Add new AI model.
- `PATCH /admin/models/:id`: Edit model.
- `DELETE /admin/models/:id`: Disable/delete model.
- `POST /admin/models/test`: Test connection to a provider.
- `GET /admin/analytics`: Get usage statistics.
- `GET /admin/logs`: Get admin audit logs.

---

## WebSocket (Socket.io)

### Namespace: `/chat`

### Events (Client -> Server)
- `subscribe`: Join a session room.
  - Payload: `{ sessionId: string }`
- `sendMessage`: Send a prompt to AI.
  - Payload: `{ sessionId: string, modelId: string, content: string, contextFiles: string[] }`

### Events (Server -> Client)
- `token`: Streaming AI response.
  - Payload: `{ sessionId: string, token: string }`
- `complete`: Final AI response and usage data.
  - Payload: `{ sessionId: string, fullContent: string, tokensUsed: number }`
- `error`: Error messages.
  - Payload: `{ message: string }`
