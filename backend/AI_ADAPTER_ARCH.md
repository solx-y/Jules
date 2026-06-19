# AI Provider Adapter Architecture

## Overview
NeoCode uses a provider-agnostic adapter layer to communicate with various AI services. This ensures that the core application logic remains independent of specific API implementations.

## Interface: `AIProvider`
Every adapter must implement this interface:

```typescript
interface AIProvider {
  streamChat(params: ChatParams): Promise<AsyncIterable<ChatToken>>;
  testConnection(): Promise<boolean>;
  calculateTokens(text: string): number;
}
```

## Supported Providers

### 1. OpenAI Adapter
- Supports GPT-4, GPT-3.5, etc.
- Uses the official `openai` Node.js library.
- Used as the base for "OpenAI-compatible" custom endpoints.

### 2. Anthropic Adapter
- Supports Claude 3 models.
- Uses `@anthropic-ai/sdk`.

### 3. Google Gemini Adapter
- Supports Gemini Pro models.
- Uses `@google/generative-ai`.

### 4. Custom/OpenAI-Compatible
- Allows Admin to add any endpoint that follows the OpenAI Chat Completions API format (e.g., Local LLMs, specialized providers).

## Adapter Registry
A `ProviderFactory` service instantiates the correct adapter based on the `provider` field in the `AIModel` database record.

## Security
- API keys are retrieved from the DB and **decrypted at runtime** using an `EncryptionService` (AES-256-GCM).
- Keys are never stored in plain text or passed to the frontend.
- Requests are proxied through the backend to prevent leaking metadata to third-party providers.
