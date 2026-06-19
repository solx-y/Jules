# NeoCode Folder Structure

```text
/
├── frontend/
│   ├── src/
│   │   ├── assets/             # Images, fonts, static icons
│   │   ├── components/
│   │   │   └── ui/             # Reusable UI (Neomorphic components)
│   │   ├── features/           # Feature-based modules
│   │   │   ├── admin/          # Admin Dashboard & Model Management
│   │   │   ├── auth/           # Login, Register, Firebase integration
│   │   │   ├── chat/           # AI Chat interface & Model selector
│   │   │   ├── editor/         # Monaco Editor integration
│   │   │   ├── explorer/       # File Tree view
│   │   │   └── preview/        # Sandboxed iframe preview
│   │   ├── hooks/              # Custom React hooks
│   │   ├── layouts/            # Page layouts (Mobile bottom-tab / Desktop multi-panel)
│   │   ├── pages/              # Main page components
│   │   ├── services/           # API clients (Axios, Socket.io)
│   │   ├── store/              # Global state (Zustand)
│   │   ├── styles/             # Tailwind & CSS variables
│   │   ├── types/              # TypeScript interfaces
│   │   └── utils/              # Helper functions
│   ├── public/                 # PWA manifest, service workers
│   └── README.md
│
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma       # Database schema
│   │   └── seed.ts             # Initial admin & sample data
│   ├── src/
│   │   ├── common/             # Global guards, pipes, interceptors
│   │   ├── config/             # Environment & App configuration
│   │   ├── modules/            # Domain-driven NestJS modules
│   │   │   ├── admin/          # Admin management API
│   │   │   ├── ai/             # AI provider adapters & logic
│   │   │   ├── analytics/      # Usage tracking & charts
│   │   │   ├── auth/           # Firebase token verification
│   │   │   ├── billing/        # Plan & Subscription logic
│   │   │   ├── files/          # Virtual file system & storage
│   │   │   └── sessions/       # Chat history & session management
│   │   ├── providers/          # Third-party integrations
│   │   │   ├── cache/          # Redis / In-memory cache
│   │   │   └── storage/        # Object storage / Local storage
│   │   └── main.ts             # Entry point
│   ├── test/                   # E2E & Unit tests
│   └── README.md
│
├── DEPLOYMENT.md               # Deployment instructions
└── STRUCTURE.md                # This file
```
