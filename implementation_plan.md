# MindEcho — AI-Powered Decision Support Platform for University Students

Build a production-ready, premium SaaS web application that helps university students navigate difficult life decisions, rehearse tough conversations, access anonymous peer wisdom, and manage financial clarity — all powered by AI.

## User Review Required

> [!IMPORTANT]
> **API Keys Needed**: This project requires API keys for **Gemini API**, **OpenAI API**, **Google OAuth**, **Cloudinary**, and **Neon PostgreSQL**. Please have these ready before deployment.

> [!WARNING]
> **Scope**: This is a very large application (~100+ files across frontend and backend). The implementation is broken into **8 phases** to ensure quality. Each phase builds on the previous one. Estimated full build time: **several hours** of agent execution.

> [!IMPORTANT]
> **Tailwind CSS**: The prompt specifies Tailwind CSS. This overrides the default CSS-only preference per your instructions.

## Open Questions

1. **AI Provider Priority**: Should the app default to **Gemini API** or **OpenAI API** as the primary provider? The plan assumes Gemini as primary with OpenAI as fallback.
2. **Voice Chat**: The prompt mentions voice chat support. Should this be implemented via browser Web Speech API (free, basic) or a paid service like Deepgram/ElevenLabs (higher quality)? The plan assumes Web Speech API.
3. **Google Calendar Integration**: The bonus feature mentions Google Calendar sync. Should this be included in the initial build or deferred to a later phase?
4. **Real Database vs. Mock**: Should we set up a real Neon PostgreSQL connection from the start, or use SQLite for local development and configure Neon for production?
5. **Docker**: Should Docker support be set up immediately, or after the core app is working?

---

## Architecture Overview

```mermaid
graph TB
    subgraph Frontend["Frontend (Next.js + TypeScript)"]
        LP[Landing Page]
        Auth[Auth Pages]
        Dash[Dashboard]
        Chat[AI Chat]
        DE[Decision Engine]
        CR[Conversation Rehearsal]
        AW[Anonymous Wisdom]
        FS[Financial Suite]
        Admin[Admin Panel]
    end

    subgraph Backend["Backend (FastAPI + Python)"]
        API[REST API v1]
        WS[WebSocket Server]
        SSE[SSE Streaming]
        AuthSvc[Auth Service]
        AISvc[AI Service]
        RAG[RAG Pipeline]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL / Neon)]
        FAISS[(FAISS Vector DB)]
        Cloud[Cloudinary Storage]
    end

    subgraph AI["AI Providers"]
        Gemini[Gemini API]
        OpenAI[OpenAI API]
        LC[LangChain]
    end

    Frontend -->|REST + SSE + WS| Backend
    Backend --> Data
    Backend --> AI
```

---

## Project Structure

```
mindecho/
├── frontend/                          # Next.js 14+ App
│   ├── app/
│   │   ├── (marketing)/               # Landing page route group
│   │   │   ├── page.tsx               # Landing page
│   │   │   └── layout.tsx
│   │   ├── (auth)/                    # Auth route group
│   │   │   ├── login/page.tsx
│   │   │   ├── signup/page.tsx
│   │   │   ├── forgot-password/page.tsx
│   │   │   └── layout.tsx
│   │   ├── (dashboard)/               # Authenticated route group
│   │   │   ├── layout.tsx             # Sidebar + Navbar layout
│   │   │   ├── page.tsx               # Dashboard home
│   │   │   ├── chat/
│   │   │   │   ├── page.tsx           # Chat list / new chat
│   │   │   │   └── [id]/page.tsx      # Individual chat
│   │   │   ├── decisions/
│   │   │   │   ├── page.tsx           # Decision engine
│   │   │   │   └── [id]/page.tsx      # Decision detail
│   │   │   ├── rehearsal/
│   │   │   │   ├── page.tsx           # Rehearsal setup
│   │   │   │   └── [id]/page.tsx      # Rehearsal session
│   │   │   ├── wisdom/page.tsx        # Anonymous wisdom
│   │   │   ├── finance/
│   │   │   │   ├── page.tsx           # Finance dashboard
│   │   │   │   ├── ctc-decoder/page.tsx
│   │   │   │   ├── expense-tracker/page.tsx
│   │   │   │   ├── budget/page.tsx
│   │   │   │   └── loan-calculator/page.tsx
│   │   │   ├── profile/page.tsx
│   │   │   ├── settings/page.tsx
│   │   │   └── admin/page.tsx
│   │   ├── layout.tsx                 # Root layout
│   │   ├── globals.css                # Global styles + Tailwind
│   │   ├── providers.tsx              # QueryClient, Theme, Auth providers
│   │   └── not-found.tsx
│   ├── components/
│   │   ├── ui/                        # Shadcn UI components
│   │   ├── layout/
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Navbar.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── ThemeToggle.tsx
│   │   ├── landing/
│   │   │   ├── Hero.tsx
│   │   │   ├── Features.tsx
│   │   │   ├── HowItWorks.tsx
│   │   │   ├── Testimonials.tsx
│   │   │   └── AnimatedBackground.tsx
│   │   ├── chat/
│   │   │   ├── ChatInterface.tsx
│   │   │   ├── MessageBubble.tsx
│   │   │   ├── ChatInput.tsx
│   │   │   ├── StreamingMessage.tsx
│   │   │   ├── ChatSidebar.tsx
│   │   │   └── ThreeDotMenu.tsx
│   │   ├── decisions/
│   │   │   ├── DecisionForm.tsx
│   │   │   ├── DecisionTree.tsx
│   │   │   ├── ProsConsList.tsx
│   │   │   ├── RiskAnalysis.tsx
│   │   │   └── OutcomePrediction.tsx
│   │   ├── rehearsal/
│   │   │   ├── PersonaSelector.tsx
│   │   │   ├── ToneSelector.tsx
│   │   │   ├── RehearsalChat.tsx
│   │   │   ├── FeedbackPanel.tsx
│   │   │   └── ConfidenceScore.tsx
│   │   ├── wisdom/
│   │   │   ├── WisdomSearch.tsx
│   │   │   ├── SynthesizedAnswer.tsx
│   │   │   └── ExperienceCluster.tsx
│   │   ├── finance/
│   │   │   ├── CTCDecoder.tsx
│   │   │   ├── SalaryBreakdown.tsx
│   │   │   ├── ExpenseForm.tsx
│   │   │   ├── BudgetPlanner.tsx
│   │   │   ├── LoanCalculator.tsx
│   │   │   ├── SalaryBenchmark.tsx
│   │   │   └── FinanceCharts.tsx
│   │   ├── admin/
│   │   │   ├── UserAnalytics.tsx
│   │   │   ├── AIUsageStats.tsx
│   │   │   └── FeedbackList.tsx
│   │   └── shared/
│   │       ├── SkeletonLoader.tsx
│   │       ├── EmptyState.tsx
│   │       ├── SearchBar.tsx
│   │       ├── VoiceButton.tsx
│   │       ├── FileUpload.tsx
│   │       └── ExportButton.tsx
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useChat.ts
│   │   ├── useStreamingResponse.ts
│   │   ├── useVoice.ts
│   │   ├── useDebounce.ts
│   │   └── useLocalStorage.ts
│   ├── lib/
│   │   ├── api.ts                     # Axios/fetch client
│   │   ├── utils.ts                   # cn() + general utils
│   │   └── validations.ts            # Zod schemas
│   ├── contexts/
│   │   ├── AuthContext.tsx
│   │   ├── ThemeContext.tsx
│   │   └── ChatContext.tsx
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── chat.service.ts
│   │   ├── decision.service.ts
│   │   ├── rehearsal.service.ts
│   │   ├── finance.service.ts
│   │   ├── wisdom.service.ts
│   │   └── admin.service.ts
│   ├── types/
│   │   ├── auth.ts
│   │   ├── chat.ts
│   │   ├── decision.ts
│   │   ├── finance.ts
│   │   └── common.ts
│   ├── public/
│   │   └── images/
│   ├── next.config.ts
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── package.json
│
├── backend/                           # FastAPI App
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                    # App creation, middleware, startup/shutdown
│   │   ├── config.py                  # Pydantic Settings
│   │   ├── database.py                # Async SQLAlchemy engine + sessions
│   │   ├── dependencies.py            # Shared FastAPI Depends
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   └── v1/
│   │   │       ├── __init__.py
│   │   │       ├── router.py          # Aggregated API router
│   │   │       ├── auth.py
│   │   │       ├── chat.py
│   │   │       ├── decisions.py
│   │   │       ├── rehearsal.py
│   │   │       ├── finance.py
│   │   │       ├── wisdom.py
│   │   │       ├── analytics.py
│   │   │       ├── profile.py
│   │   │       └── feedback.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── base.py               # DeclarativeBase
│   │   │   ├── user.py
│   │   │   ├── chat.py
│   │   │   ├── message.py
│   │   │   ├── decision.py
│   │   │   ├── experience.py
│   │   │   ├── finance.py
│   │   │   ├── offer_letter.py
│   │   │   ├── budget.py
│   │   │   └── feedback.py
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py
│   │   │   ├── chat.py
│   │   │   ├── decision.py
│   │   │   ├── finance.py
│   │   │   ├── profile.py
│   │   │   └── common.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── auth_service.py
│   │   │   ├── chat_service.py
│   │   │   ├── decision_service.py
│   │   │   ├── rehearsal_service.py
│   │   │   ├── finance_service.py
│   │   │   ├── wisdom_service.py
│   │   │   ├── analytics_service.py
│   │   │   └── ai_service.py          # LangChain orchestration
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   ├── user_repo.py
│   │   │   ├── chat_repo.py
│   │   │   ├── decision_repo.py
│   │   │   ├── finance_repo.py
│   │   │   ├── experience_repo.py
│   │   │   └── feedback_repo.py
│   │   ├── ai/
│   │   │   ├── __init__.py
│   │   │   ├── llm_factory.py         # Gemini/OpenAI model factory
│   │   │   ├── chains.py             # LangChain chains
│   │   │   ├── prompts.py            # Prompt templates
│   │   │   ├── embeddings.py         # Embedding generation
│   │   │   ├── rag.py                # RAG pipeline
│   │   │   ├── vector_store.py       # FAISS management
│   │   │   └── pii_filter.py         # PII detection & removal
│   │   ├── middleware/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py               # JWT verification middleware
│   │   │   ├── rate_limit.py         # Rate limiting
│   │   │   └── cors.py               # CORS configuration
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── security.py           # Password hashing, JWT utils
│   │       ├── file_processing.py    # PDF parsing, image handling
│   │       ├── email.py              # OTP email sending
│   │       └── encryption.py         # E2E encryption helpers
│   ├── alembic/
│   │   ├── versions/
│   │   ├── env.py
│   │   └── script.py.mako
│   ├── tests/
│   │   ├── test_auth.py
│   │   ├── test_chat.py
│   │   └── conftest.py
│   ├── alembic.ini
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
│
├── docker-compose.yml
├── .env.example
├── Makefile
└── README.md
```

---

## Proposed Changes

### Phase 1: Project Scaffolding & Configuration

Set up the monorepo structure, initialize both frontend and backend projects, and configure all tooling.

---

#### [NEW] Root Configuration Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Orchestrate frontend, backend, and PostgreSQL containers |
| `.env.example` | Template for all environment variables |
| `Makefile` | Common dev commands (`make dev`, `make install`, etc.) |
| `README.md` | Project documentation, setup guide, architecture overview |

#### [NEW] Frontend Initialization

- Initialize Next.js 14+ with App Router, TypeScript, Tailwind CSS, ESLint
- Install and configure Shadcn UI with deep navy dark theme
- Install dependencies: `framer-motion`, `@tanstack/react-query`, `react-hook-form`, `zod`, `axios`, `lucide-react`, `recharts`
- Configure `tailwind.config.ts` with custom color palette (deep navy, glassmorphism variables)
- Set up `globals.css` with premium design tokens

#### [NEW] Backend Initialization

- Create FastAPI project structure with all directories
- Set up `requirements.txt` with: `fastapi`, `uvicorn`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `python-jose`, `passlib`, `python-multipart`, `langchain`, `langchain-google-genai`, `langchain-openai`, `langchain-community`, `faiss-cpu`, `pydantic-settings`, `authlib`, `httpx`, `cloudinary`, `slowapi`, `pypdf`, `pillow`
- Configure `app/config.py` with pydantic-settings
- Configure `app/database.py` with async SQLAlchemy

---

### Phase 2: Database Schema & Authentication

---

#### [NEW] PostgreSQL Schema (`backend/app/models/`)

Complete database schema with the following tables:

| Table | Key Fields |
|-------|-----------|
| `users` | id (UUID), email, name, university, department, year, avatar_url, auth_provider, hashed_password, is_admin, is_active, anonymous_id, created_at |
| `chats` | id (UUID), user_id (FK), title, is_pinned, is_archived, folder, module_type (general/decision/rehearsal/wisdom), created_at, updated_at |
| `messages` | id (UUID), chat_id (FK), role (user/assistant/system), content, metadata_json, created_at |
| `decisions` | id (UUID), user_id (FK), chat_id (FK), title, description, status, pros_cons_json, risk_analysis_json, decision_tree_json, outcome_prediction, created_at |
| `anonymous_experiences` | id (UUID), anonymous_user_id, category, content_encrypted, embedding_vector, sentiment, tags, created_at |
| `offer_letters` | id (UUID), user_id (FK), company, file_url, parsed_data_json (base, bonus, stocks, etc.), created_at |
| `budgets` | id (UUID), user_id (FK), month, year, category, amount, type (income/expense), notes, created_at |
| `rehearsal_sessions` | id (UUID), user_id (FK), chat_id (FK), persona, tone, feedback_json, confidence_score, created_at |
| `feedback` | id (UUID), user_id (FK), type, content, rating, created_at |
| `otp_codes` | id (UUID), email, code, expires_at, is_used |

#### [NEW] Authentication System (`backend/app/api/v1/auth.py`, `backend/app/services/auth_service.py`, `backend/app/utils/security.py`)

- **JWT Authentication**: Access tokens (15min) + Refresh tokens (7 days)
- **Google OAuth**: Login via Google, auto-create user account
- **University Email Login**: Register with .edu email, verify via OTP
- **OTP Verification**: 6-digit code sent to email, 10min expiry
- **Forgot Password**: Reset via email OTP flow
- **Middleware**: `get_current_user` dependency for protected routes

#### [NEW] Alembic Migrations (`backend/alembic/`)

- Configure async Alembic with PostgreSQL
- Generate initial migration for all tables

---

### Phase 3: Landing Page & Auth UI

---

#### [NEW] Landing Page (`frontend/app/(marketing)/page.tsx`)

Premium landing page with:
- **Hero Section**: Large animated title with gradient text, subtitle, CTA buttons ("Get Started" / "Learn More"), animated particle/wave background using Canvas/Framer Motion
- **Feature Cards**: 4 glassmorphic cards with icons for each module (Decision Engine, Conversation Rehearsal, Anonymous Wisdom, Financial Suite) with hover animations
- **How It Works**: 3-step animated flow with connecting lines
- **Architecture Diagram**: Visual tech stack display
- **Testimonials**: Carousel of student testimonials with avatar, quote, university
- **Footer**: Links, social icons, newsletter signup

#### [NEW] Auth Pages (`frontend/app/(auth)/`)

- **Login Page**: Google OAuth button, email/password form, "Forgot Password" link, glassmorphic card on dark navy background
- **Signup Page**: Name, university email, password, department, year selection, Google signup option
- **Forgot Password**: Email input → OTP verification → New password
- **OTP Verification**: 6-digit input with auto-focus, countdown timer, resend option

#### [NEW] Auth Context & Hooks (`frontend/contexts/AuthContext.tsx`, `frontend/hooks/useAuth.ts`)

- JWT token management (localStorage + axios interceptors)
- Auto-refresh tokens
- Protected route wrapper component
- User state management

---

### Phase 4: Dashboard Layout & Navigation

---

#### [NEW] Dashboard Layout (`frontend/app/(dashboard)/layout.tsx`)

- **Sidebar**: Collapsible, animated sidebar with navigation links, pinned chats, recent chats, folders, search, new chat button. Module icons for each section. Glassmorphic design.
- **Top Navbar**: Search bar, notification bell with badge, dark mode toggle, user avatar with dropdown menu
- **Content Area**: Main content with smooth page transitions via Framer Motion

#### [NEW] Dashboard Home (`frontend/app/(dashboard)/page.tsx`)

- Welcome message with user's name
- Quick action cards (Start Decision, Rehearse Conversation, Ask Wisdom, Decode CTC)
- Recent conversations list with module badges
- Analytics cards (total conversations, decisions made, savings tracked)
- Activity timeline

#### [NEW] Layout Components (`frontend/components/layout/`)

- `Sidebar.tsx` — Full sidebar with all navigation, chat management, folder support
- `Navbar.tsx` — Top navigation bar
- `ThemeToggle.tsx` — Dark/light mode toggle with smooth animation
- `Footer.tsx` — Minimal footer for marketing pages

---

### Phase 5: AI Chat System (Core)

This is the heart of the application — a ChatGPT-like interface with streaming responses.

---

#### [NEW] Chat Backend (`backend/app/api/v1/chat.py`, `backend/app/services/chat_service.py`)

- **CRUD**: Create, read, update, delete conversations
- **Streaming**: SSE endpoint for streaming AI responses
- **History**: Full conversation history with pagination
- **Actions**: Pin, archive, rename, duplicate, share conversations
- **Export**: Export as PDF or Markdown
- **Search**: Full-text search across conversations

#### [NEW] AI Service (`backend/app/services/ai_service.py`, `backend/app/ai/`)

- **LLM Factory** (`llm_factory.py`): Configurable model selection (Gemini Pro / GPT-4o)
- **Prompt Templates** (`prompts.py`): System prompts for each module (general chat, decision analysis, conversation rehearsal, wisdom synthesis)
- **RAG Pipeline** (`rag.py`): Retrieve relevant anonymous experiences, inject as context
- **Conversation Memory**: Per-session conversation buffer with LangChain memory
- **Streaming**: Async generator for SSE streaming via LangChain `astream()`

#### [NEW] Chat Frontend (`frontend/app/(dashboard)/chat/`, `frontend/components/chat/`)

- **ChatInterface.tsx**: Main chat view with message list, input area, streaming support
- **MessageBubble.tsx**: User/AI message bubbles with markdown rendering, code blocks, tables, copy button
- **ChatInput.tsx**: Multi-line input with send button, voice button, file attach button, stop generation button
- **StreamingMessage.tsx**: Typing animation with real-time token rendering
- **ChatSidebar.tsx**: Conversation list in sidebar with search, folders, pin/archive indicators
- **ThreeDotMenu.tsx**: Rename, pin, archive, delete, export, share, duplicate actions

#### [NEW] Streaming Hook (`frontend/hooks/useStreamingResponse.ts`)

- EventSource-based SSE consumer
- Real-time token accumulation
- Stop generation support
- Error handling and retry logic

---

### Phase 6: Main Modules

---

#### Module 1: Decision & Identity Engine

##### [NEW] Backend (`backend/app/api/v1/decisions.py`, `backend/app/services/decision_service.py`)

- Accept decision description, run multi-step AI analysis
- Generate: follow-up questions, pros/cons, decision tree JSON, risk analysis, outcome predictions
- Retrieve similar anonymous experiences via RAG
- Store decision records with full analysis

##### [NEW] Frontend (`frontend/app/(dashboard)/decisions/`, `frontend/components/decisions/`)

- **DecisionForm.tsx**: Rich text input for describing the decision, example suggestions
- **DecisionTree.tsx**: Interactive decision tree visualization (using D3.js or custom SVG)
- **ProsConsList.tsx**: Animated pros/cons cards with AI-generated content
- **RiskAnalysis.tsx**: Risk matrix visualization with probability/impact
- **OutcomePrediction.tsx**: Timeline-style outcome predictions with confidence scores

---

#### Module 2: Conversation Rehearsal Bot

##### [NEW] Backend (`backend/app/api/v1/rehearsal.py`, `backend/app/services/rehearsal_service.py`)

- Persona selection (Parent, Professor, Friend, Partner, Recruiter, Placement Officer, Faculty Advisor)
- Tone selection (Strict, Supportive, Emotional, Angry, Logical)
- AI roleplay with persona-specific system prompts
- Post-session feedback generation: confidence score, alternative responses, communication tips
- Voice chat support via WebSocket

##### [NEW] Frontend (`frontend/app/(dashboard)/rehearsal/`, `frontend/components/rehearsal/`)

- **PersonaSelector.tsx**: Visual persona cards with avatars and descriptions
- **ToneSelector.tsx**: Tone selection with slider or card interface
- **RehearsalChat.tsx**: Chat interface styled as a rehearsal (different from general chat)
- **FeedbackPanel.tsx**: Post-rehearsal analysis with scores, tips, alternative phrases
- **ConfidenceScore.tsx**: Animated confidence meter/gauge
- **VoiceButton.tsx**: Microphone button with wave animation for voice input

---

#### Module 3: Anonymous Wisdom Engine

##### [NEW] Backend (`backend/app/api/v1/wisdom.py`, `backend/app/services/wisdom_service.py`)

- Accept emotional/situational queries
- Retrieve similar anonymous experiences via FAISS vector search
- Cluster retrieved experiences by theme
- AI-synthesize a single unified response (no raw messages shown)
- PII filtering on all stored experiences

##### [NEW] Frontend (`frontend/app/(dashboard)/wisdom/`, `frontend/components/wisdom/`)

- **WisdomSearch.tsx**: Large search input with suggested prompts ("I feel lost", "I chose the wrong branch")
- **SynthesizedAnswer.tsx**: Beautiful card displaying the AI-synthesized response with source count
- **ExperienceCluster.tsx**: Visual theme clusters showing categories of related experiences

---

#### Module 4: Financial Clarity Suite

##### [NEW] Backend (`backend/app/api/v1/finance.py`, `backend/app/services/finance_service.py`)

- **CTC Decoder**: Upload PDF offer letter → AI extracts salary components (base, bonus, stocks, joining bonus, variable pay) → calculate take-home, monthly income, tax
- **Expense Tracker**: CRUD for expense entries with categories (hostel, mess, rent, travel, food, shopping)
- **Budget Planner**: Monthly budget creation with category allocations and tracking
- **Loan Calculator**: Education loan EMI calculation, interest computation, salary impact analysis
- **Salary Benchmarking**: Anonymous branch-wise salary statistics

##### [NEW] Frontend (`frontend/app/(dashboard)/finance/`, `frontend/components/finance/`)

- **CTCDecoder.tsx**: Drag-and-drop PDF upload, parsed salary breakdown with editable fields
- **SalaryBreakdown.tsx**: Donut/pie chart visualization of salary components using Recharts
- **ExpenseForm.tsx**: Quick expense entry with category selection and amount
- **BudgetPlanner.tsx**: Monthly budget grid with progress bars per category
- **LoanCalculator.tsx**: Interactive loan calculator with sliders for amount, rate, tenure + EMI schedule table
- **SalaryBenchmark.tsx**: Bar/box charts showing branch-wise salary distributions
- **FinanceCharts.tsx**: Shared chart components (line, bar, donut) using Recharts

---

### Phase 7: Profile, Settings, Admin & Bonus Features

---

#### [NEW] Profile Page (`frontend/app/(dashboard)/profile/page.tsx`)

- Avatar upload (Cloudinary)
- Editable fields: name, university, department, year
- Privacy settings toggle
- API key management (user's own Gemini/OpenAI keys)
- Theme preference

#### [NEW] Settings Page (`frontend/app/(dashboard)/settings/page.tsx`)

- Dark mode toggle
- Notification preferences
- Language selection
- Privacy controls
- Delete account (with confirmation)

#### [NEW] Admin Panel (`frontend/app/(dashboard)/admin/page.tsx`, `frontend/components/admin/`)

- **UserAnalytics.tsx**: Total users, active users, registrations over time (charts)
- **AIUsageStats.tsx**: API calls, tokens used, cost tracking
- **FeedbackList.tsx**: User feedback with ratings, filterable list
- Anonymous insights dashboard
- Reports generation

#### [NEW] Bonus Features

- **Mood Journal**: Simple daily mood entry with emoji selector and notes
- **Decision Timeline**: Visual timeline of all past decisions and their outcomes
- **File Upload**: Generic file upload component supporting PDF, images, voice recordings
- **Export**: PDF and Markdown export for conversations, decisions, financial reports
- **Keyboard Shortcuts**: `Ctrl+K` for search, `Ctrl+N` for new chat, `Ctrl+/` for shortcuts panel

---

### Phase 8: Polish, Testing & Deployment

---

#### UI Polish

- Skeleton loaders on every data-fetching component
- Toast notifications for all user actions (success, error, info)
- Empty states with illustrations for no-data scenarios
- Infinite scrolling on conversation lists
- Smooth page transitions with Framer Motion `AnimatePresence`
- Responsive design testing (mobile, tablet, desktop)
- Accessibility audit (ARIA labels, keyboard navigation, focus management)

#### [NEW] Backend Tests (`backend/tests/`)

- Auth endpoint tests (login, register, refresh, Google OAuth)
- Chat CRUD tests
- Decision engine tests
- Finance calculation tests
- Use `pytest` + `httpx.AsyncClient`

#### [NEW] Deployment Configuration

| Component | Platform | Config File |
|-----------|----------|-------------|
| Frontend | Vercel | `vercel.json` |
| Backend | Railway/Render | `Dockerfile`, `Procfile` |
| Database | Neon PostgreSQL | Connection string in `.env` |
| Storage | Cloudinary | API keys in `.env` |

#### [NEW] Docker Support

- `frontend/Dockerfile` — Multi-stage build for Next.js
- `backend/Dockerfile` — Python 3.11+ with uvicorn
- `docker-compose.yml` — Orchestrate all services with PostgreSQL

#### [NEW] Environment Variables (`.env.example`)

```env
# Database
DATABASE_URL=postgresql+asyncpg://user:password@host:5432/mindecho

# JWT
JWT_SECRET_KEY=your-secret-key
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7

# Google OAuth
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_REDIRECT_URI=http://localhost:8000/api/v1/auth/google/callback

# AI
GEMINI_API_KEY=your-gemini-key
OPENAI_API_KEY=your-openai-key

# Cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud
CLOUDINARY_API_KEY=your-key
CLOUDINARY_API_SECRET=your-secret

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

---

## Verification Plan

### Automated Tests

```bash
# Backend tests
cd backend && python -m pytest tests/ -v

# Frontend build check
cd frontend && npm run build

# Lint checks
cd frontend && npm run lint
cd backend && ruff check app/
```

### Manual Verification

1. **Landing Page**: Verify animations, responsiveness, glassmorphic design, CTA buttons
2. **Auth Flow**: Test Google login, email signup, OTP verification, password reset
3. **Dashboard**: Verify sidebar navigation, theme toggle, search, notifications
4. **AI Chat**: Test streaming responses, markdown rendering, conversation management
5. **Decision Engine**: Submit a decision, verify pros/cons, decision tree, risk analysis output
6. **Rehearsal Bot**: Select persona + tone, run a rehearsal session, verify feedback
7. **Wisdom Engine**: Submit emotional query, verify synthesized response
8. **Finance Suite**: Upload a mock offer letter PDF, track expenses, calculate loan EMI
9. **Admin Panel**: Verify analytics charts, user metrics, feedback list
10. **Responsive**: Test on mobile viewport sizes
11. **Performance**: Verify skeleton loaders, lazy loading, smooth transitions
