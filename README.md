# Pulse — Real-Time Chat Application with AI Assistant

Pulse is a full-stack real-time messaging application featuring one-to-one and group conversations, an optional AI reply assistant, push notifications, and Google and email authentication.

Built with Django, Django REST Framework, Django Channels, and React Native, Pulse demonstrates practical full-stack development, real-time communication, secure authentication, asynchronous processing, and AI integration.

## Live Application and Downloads

- **Web Application:** https://pulse-web-rtz0.onrender.com
- **Android Application:** Available as an APK in this GitHub repository.
- **Backend:** Django backend hosted on Render and shared by the web and mobile applications.

The web application and Android application are separate clients that communicate with the same backend infrastructure.

## Key Features

### Real-Time Messaging
- One-to-one and group conversations.
- Real-time message delivery using WebSockets.
- Message editing and soft deletion.
- Emoji reactions.
- Typing indicators and online presence.

### AI Reply Assistant
- Optional AI assistance that can be enabled per conversation.
- AI-generated reply suggestions powered by the Groq API.
- Users can accept, edit, or dismiss suggested replies.
- Asynchronous AI generation through Celery.

### Authentication and Security
- Email and password registration and login.
- Native Google Sign-In on Android and Web.
- JWT authentication with refresh-token rotation and blacklisting.
- Automatic access-token refresh in the mobile application.

### Notifications
- Push notifications for new messages and AI suggestions.
- Firebase Cloud Messaging integration.
- In-app notification records and delivery.

### User Interface
- Dark-themed interface.
- Shared mobile application components.
- Conversation and profile management.

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, Django 4.1, Django REST Framework |
| Real-time Communication | Django Channels, Daphne, WebSockets |
| Database | PostgreSQL (production), SQLite (local development) |
| Caching and Messaging | Redis |
| Background Processing | Celery |
| AI Integration | Groq API (`openai/gpt-oss-20b`) |
| Mobile Application | React Native, Expo SDK 54, Expo Router |
| State Management | Zustand |
| API Communication | Axios |
| Authentication | Simple JWT, Native Google Sign-In |
| Push Notifications | Firebase Admin SDK, Expo Notifications |
| Error Tracking | Sentry |
| Testing | Django Test Framework, Jest, jest-expo |
| Deployment | Render, Expo Application Services (EAS) |

## System Architecture

Pulse has two application clients: a web frontend and a React Native Android application. Both communicate with a shared Django backend hosted on Render.

The backend provides REST API endpoints for application operations and real-time communication infrastructure using Django Channels and WebSockets. PostgreSQL stores production data, while Redis supports the production channel layer and asynchronous task processing.

Celery handles background operations, including AI reply generation and notification delivery. The Groq API provides AI-generated reply suggestions, while Firebase Cloud Messaging supports push notifications.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENTS["Application Clients"]
        WEB["Web Frontend<br/>Hosted on Render"]
        MOBILE["React Native Android App<br/>APK in GitHub Repository"]
    end

    subgraph BACKEND["Shared Django Backend — Render"]
        API["Django REST Framework<br/>REST API"]
        WS["Django Channels + Daphne<br/>WebSocket Server"]
        AUTH["JWT Authentication"]
        CELERY["Celery Background Workers"]
    end

    subgraph INFRA["Production Infrastructure"]
        DB[("PostgreSQL")]
        REDIS[("Redis")]
    end

    subgraph EXTERNAL["External Services"]
        GROQ["Groq API<br/>AI Reply Suggestions"]
        FIREBASE["Firebase Cloud Messaging<br/>Push Notifications"]
        SENTRY["Sentry<br/>Error Tracking"]
    end

    WEB --> API
    MOBILE --> API
    MOBILE <-->|"Real-time messaging"| WS
    WEB <-->|"Real-time messaging"| WS

    API --> AUTH
    API --> DB
    WS --> DB
    WS <--> REDIS

    API -->|"Queue background tasks"| REDIS
    REDIS --> CELERY

    CELERY -->|"AI generation"| GROQ
    CELERY -->|"Push notifications"| FIREBASE

    API -.-> SENTRY
    WS -.-> SENTRY
    CELERY -.-> SENTRY
```

## Project Structure

```text
pulse-chat-app/
├── backend/                 Django REST API + WebSocket server
│   ├── apps/
│   │   ├── users/            Auth, registration, profile, device tokens
│   │   ├── chat/             Chat rooms, messages, reactions, WebSocket consumer
│   │   ├── ai_assistant/     AI config + Groq-powered suggestion generation
│   │   └── notifications/    In-app + push notification records and delivery
│   └── core/                 Settings, URL routing, ASGI/WSGI entrypoints
├── mobile/                  Expo React Native app
│   └── app/
│       ├── (screens)/         Login, register, chats, chat detail, profile, new-group
│       ├── components/        Shared UI (TopBar, SideMenu)
│       ├── store/             Zustand stores (auth, chat)
│       ├── services/          API client
│       └── hooks/             useWebSocket
└── docs/
    └── adr/                  Architecture Decision Records
```

## Local Development Setup

### Backend

```cmd
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python manage.py migrate
python manage.py runserver
```

Required `.env` values for local development:

- `DJANGO_SECRET_KEY`
- `GROQ_API_KEY`
- `GOOGLE_OAUTH_CLIENT_ID`
- `GOOGLE_OAUTH_CLIENT_SECRET`
- `FIREBASE_CREDENTIALS_JSON`

Leave `DATABASE_URL` and `REDIS_HOST` blank locally. The application automatically falls back to SQLite and an in-memory channel layer.

See [ADR-001](docs/adr/001-local-dev-fallbacks.md).

### Mobile Application

```cmd
cd mobile
npm install
copy .env.example .env.local
npx eas-cli build --profile development --platform android
npm start -- --clear
```

Google Sign-In on Android requires a Development Build rather than Expo Go.

See [ADR-003](docs/adr/003-native-google-signin.md).

## Testing

### Backend

The backend test suite contains 28 tests covering authentication, chat rooms, messaging, the AI assistant, and notifications.

```cmd
cd backend
python manage.py test
```

### Mobile

The mobile test suite contains 11 tests covering authentication and chat state management.

```cmd
cd mobile
npm test
```

## Data Model

See [docs/ERD.md](docs/ERD.md) for the full entity-relationship diagram.

## Architecture Decision Records

See [docs/adr/](docs/adr/) for the reasoning behind key technical choices, including:

- Local development fallbacks.
- WebSocket authentication.
- Native versus browser-based Google Sign-In.
- Persistent EAS keystore.
- Error tracking.

## Deployment

- **Web Frontend:** Hosted on Render.
- **Backend:** Django REST API and WebSocket services hosted on Render.
- **Database:** PostgreSQL in production.
- **Real-Time Infrastructure:** Django Channels and Redis.
- **Background Processing:** Celery.
- **Android Application:** Built and distributed as an APK through Expo Application Services (EAS), with the APK available in this GitHub repository.

## Developer

**Daniel Adebote**

- GitHub: https://github.com/ADEBOTE-DANIEL
- LinkedIn: https://www.linkedin.com/in/daniel-adebote-37101833a

Pulse was developed as a practical software engineering portfolio project.
