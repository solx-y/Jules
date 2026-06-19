# NeoCode Authentication & Admin Architecture

## Authentication Flow

### 1. Client-Side (React)
- **Firebase Auth**: Used for Register/Login (Email/Password + Google).
- **Persistence**: Firebase handles token persistence.
- **Mock Mode**:
  - Enabled via `VITE_USE_MOCK_AUTH=true`.
  - Bypasses Firebase SDK.
  - Returns a hardcoded JWT/token for development.
- **State**: `useAuth` hook and Zustand store `useAuthStore` manage user state and tokens.

### 2. Token Handling
- On every request to the backend, the `Authorization: Bearer <id_token>` header is added via an Axios interceptor.

### 3. Backend Verification (NestJS)
- **Guard**: `FirebaseGuard` or `AuthGuard`.
- **Firebase Admin SDK**: Verifies the token.
- **User Sync**: If it's a new UID, a record is created in PostgreSQL with default `FREE` plan.
- **Mock Guard**: If `USE_MOCK_AUTH=true` in backend, it bypasses Firebase Admin SDK and validates the mock token.

---

## Admin Panel Architecture

### 1. Access Control
- **Backend**: `RolesGuard` ensures only `Role.ADMIN` can access `/api/admin/*` routes.
- **Frontend**: Protected Route component `<AdminRoute />` checks `user.role === 'ADMIN'`.

### 2. Dashboard Components
- **Sidebar**: Navigation between Models, Users, Analytics, and Logs.
- **Model Management**: CRUD interface for AI models. Includes a "Test Connection" button that triggers a backend probe to the provider.
- **User Management**: Searchable table of users with action menus for plan management.
- **Analytics**: Visualizations using `Recharts` for requests per model and user growth.

### 3. Security
- API keys for AI providers are **stored encrypted** in the database.
- The Admin Panel UI never receives the raw API keys, only masked versions or confirmation of existence.
- Admin actions are logged in the `AdminLog` table.
