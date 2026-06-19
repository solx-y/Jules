# NeoCode Deployment Guide

## Frontend (Vercel)

### Environment Variables
- `VITE_API_URL`: Backend URL (e.g., `https://neocode-api.onrender.com/api`)
- `VITE_WS_URL`: WebSocket URL (e.g., `wss://neocode-api.onrender.com`)
- `VITE_FIREBASE_API_KEY`: ...
- `VITE_FIREBASE_AUTH_DOMAIN`: ...
- `VITE_FIREBASE_PROJECT_ID`: ...
- `VITE_USE_MOCK_AUTH`: `false` (Production)

### Build Command
- `npm run build` or `vite build`
- Output directory: `dist`

---

## Backend (Render)

### Environment Variables
- `PORT`: `3000`
- `DATABASE_URL`: PostgreSQL connection string.
- `FIREBASE_PROJECT_ID`: ...
- `FIREBASE_PRIVATE_KEY`: ...
- `FIREBASE_CLIENT_EMAIL`: ...
- `ENCRYPTION_KEY`: 32-byte hex string for AES-256.
- `JWT_SECRET`: Secret for internal tokens (if used).
- `ADMIN_EMAIL`: `admin@example.com`
- `CORS_ORIGIN`: Your Vercel frontend URL.

### Build Command
- `npm install`
- `npx prisma generate`
- `npm run build`

### Start Command
- `npm run start:prod` (NestJS)

---

## Database (PostgreSQL)
- Hosted on Render or Supabase.
- Initial setup: `npx prisma db push` followed by the seed script `npm run seed`.
