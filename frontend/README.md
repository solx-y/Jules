# NeoCode Frontend

Mobile-first, Cursor-like AI IDE built as a PWA.

## Features
- **Monaco Editor**: Powerful code editing on any device.
- **AI Chat**: Stream responses from multiple AI models (OpenAI, Anthropic, Gemini, etc.).
- **File Explorer**: Manage files and folders in a virtual workspace.
- **Live Preview**: Sandboxed iframe for HTML/CSS/JS projects.
- **Admin Panel**: Manage models, users, and view analytics.
- **Neomorphism UI**: Black & White soft UI design.

## Tech Stack
- React + Vite + TypeScript
- TailwindCSS
- Zustand (State Management)
- Firebase Auth
- Monaco Editor
- Recharts (Analytics)

## Getting Started

### Prerequisites
- Node.js (v18+)
- Firebase Project

### Installation
1. `cd frontend`
2. `npm install`
3. `cp .env.example .env` (Update with your Firebase and Backend details)

### Development
```bash
npm run dev
```

### Build
```bash
npm run build
```

## Environment Variables
See `.env.example` for the required configuration.
