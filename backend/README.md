# NeoCode Backend

Modular NestJS API for the NeoCode AI IDE.

## Features
- **NestJS Architecture**: Clean, modular, and maintainable.
- **Prisma ORM**: Type-safe database access with PostgreSQL.
- **AI Adapter Layer**: Unified interface for OpenAI, Anthropic, Gemini, and custom endpoints.
- **WebSocket Streaming**: Real-time AI response streaming via Socket.io.
- **Secure Storage**: AES-256 encryption for provider API keys.
- **RBAC**: Role-based access control for users and admins.

## Tech Stack
- Node.js + NestJS + TypeScript
- PostgreSQL + Prisma
- Firebase Admin SDK (Auth verification)
- Socket.io
- Redis (Cache)

## Getting Started

### Prerequisites
- Node.js (v18+)
- PostgreSQL instance
- Firebase Service Account

### Installation
1. `cd backend`
2. `npm install`
3. `cp .env.example .env` (Update with your credentials)

### Database Setup
```bash
npx prisma db push
npm run seed
```

### Development
```bash
npm run start:dev
```

## Environment Variables
See `.env.example` for the required configuration.
