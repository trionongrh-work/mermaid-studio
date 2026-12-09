# Mermaid Studio – Production-Grade Full-Stack Mermaid Live Editor

[![Next.js 15](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![Bun](https://img.shields.io/badge/Bun-v1.4+-fbf0df?style=flat-square&logo=bun)](https://bun.sh/)
[![TypeScript Strict](https://img.shields.io/badge/TypeScript-Strict_Mode-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Prisma ORM](https://img.shields.io/badge/Prisma-SQLite_WAL-2D3748?style=flat-square&logo=prisma)](https://www.prisma.io/)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-v3-38B2AC?style=flat-square&logo=tailwind-css)](https://tailwindcss.com/)
[![Mermaid.js](https://img.shields.io/badge/Mermaid.js-v11-FF3E00?style=flat-square&logo=mermaid)](https://mermaid.js.org/)
[![Vitest](https://img.shields.io/badge/Vitest-35_Passing-729B1B?style=flat-square&logo=vitest)](https://vitest.dev/)
[![Docker Ready](https://img.shields.io/badge/Docker-Bun_Alpine-2496ED?style=flat-square&logo=docker)](https://www.docker.com/)

A modern, high-performance, full-stack live Mermaid diagram editor inspired by Mermaid Live Editor, powered by **Bun** for ultra-fast package management, TypeScript script execution, and runtime builds. Built with professional developer-tool UX, strict security boundaries, SQLite WAL persistence, and optimistic concurrency control.

---

## 🚀 Key Highlights & Capabilities

- **Monaco Code Editor**: Professional syntax highlighting for Mermaid diagrams, line numbers, bracket matching, code folding, smooth scrolling, and custom dark/light themes.
- **Live SVG Preview**: Real-time debounced rendering with zero crashes; persists the last valid preview during syntax errors and displays informative error banners.
- **Optimistic Concurrency Control**: Tracks integer revision counters across concurrent sessions and prevents stale edits from silently overwriting newer diagram states with an interactive side-by-side diff conflict resolver.
- **Reliable Autosave Engine**: 800ms debounced persistence, in-flight cancellation via `AbortController`, transient failure retries, and `beforeunload` unsaved change protection.
- **Multi-Tab Workspace**: Work on multiple diagrams simultaneously with preserved unsaved buffers across tab switches.
- **Version History & Diff Viewer**: Automatic milestone snapshots, manual version tagging, and unified code diff viewer with non-destructive version restore (creates new revisions without erasing history).
- **Comprehensive Template Registry**: 10+ categorized production-grade templates covering Microservices Architecture, OAuth2 Flows, Database ERDs, CI/CD Pipelines, UML Classes, and Project Timelines.
- **Vector & Raster Export**: Clean SVG export, 2x/3x high-resolution PNG with optional transparent background, proportional A4 PDF export, and portable JSON project formats.
- **Security Hardening**: Enforces `securityLevel: 'strict'`, sanitizes output SVG with DOMPurify, blocks `javascript:` execution schemes and `<script>` injections, and validates input via Zod schemas.

---

## 🏗️ Technology Stack

| Component | Technology | Version / Specification |
| :--- | :--- | :--- |
| **Runtime & Package Manager** | Bun | v1.4+ (Fast execution, native TS runner) |
| **Framework** | Next.js App Router | 15.x (React 19, React Server Components) |
| **Language** | TypeScript | Strict mode (`"strict": true`) |
| **Code Editor** | Monaco Editor | Custom Monarch syntax tokenization |
| **Diagram Engine** | Mermaid.js | 11.x with strict security |
| **Database & ORM**| SQLite + Prisma ORM | WAL mode, foreign keys enforced |
| **Client State** | Zustand | Multi-tab dirty tracking & concurrency state |
| **Styling & UI** | Tailwind CSS + Radix UI | shadcn/ui design patterns, CSS variables |
| **Validation** | Zod | Server actions, route handlers, file imports |
| **Sanitization** | DOMPurify | SVG sanitization against stored XSS |
| **Testing** | Vitest & Playwright | Unit, integration, and E2E test suites |

---

## 📦 Getting Started with Bun

### Prerequisites
- [Bun](https://bun.sh/) (v1.2+)

### 1. Installation
Clone the repository and install dependencies with Bun:
```bash
git clone <repository-url>
cd mermaid
bun install
```

### 2. Environment Configuration
Create a `.env` file:
```bash
cp .env.example .env
```
Default configuration:
```env
DATABASE_URL="file:../data/mermaid.db"
NODE_ENV="development"
PORT=3000
HOST="0.0.0.0"
```

### 3. Database Initialization & Seeding
Push the schema to SQLite and seed default workspaces and diagrams:
```bash
bun run db:push
bun run db:seed
```

### 4. Run Development Server
```bash
bun run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🛠️ Available Scripts (Bun)

| Script | Command | Purpose |
| :--- | :--- | :--- |
| `bun run dev` | `next dev` | Start development server with hot-reloading |
| `bun run build` | `next build` | Create optimized production build |
| `bun run start` | `next start` | Start production server |
| `bun run lint` | `eslint .` | Lint codebase with ESLint 9 |
| `bun run typecheck`| `tsc --noEmit` | Strict TypeScript compiler validation |
| `bun run test` | `vitest run` | Run Vitest unit & integration test suite |
| `bun run test:e2e` | `playwright test` | Run Playwright end-to-end browser tests |
| `bun run db:push` | `bunx prisma db push` | Push schema changes to SQLite database |
| `bun run db:seed` | `bun run prisma/seed.ts` | Seed database using Bun native TypeScript runner |
| `bun run backup` | `bun run scripts/backup.ts` | Create timestamped database backup in `data/backups/` |
| `bun run restore`| `bun run scripts/restore.ts` | Safely restore database from latest or selected backup |

---

## 🐳 Docker Deployment with Bun

The project includes a multi-stage Dockerfile based on `oven/bun:1-alpine` that builds an optimized standalone production container with non-root security.

### Build & Run with Docker Compose
```bash
docker compose up -d --build
```

### Build & Run Manually
```bash
docker build -t mermaid-studio .
docker run -d \
  --name mermaid-studio \
  -p 3000:3000 \
  -v mermaid_data:/app/data \
  mermaid-studio
```

---

## 📚 Technical Documentation

For in-depth architectural and operational documentation:
- [ARCHITECTURE.md](file:///f:/project/mermaid/ARCHITECTURE.md) – Layered service/repository architecture, autosave engine, and concurrency model.
- [DATABASE.md](file:///f:/project/mermaid/DATABASE.md) – Entity-relationship diagrams, SQLite WAL configuration, and backup/restore procedures with Bun.
- [SECURITY.md](file:///f:/project/mermaid/SECURITY.md) – Threat modeling, Mermaid sanitization rules, and Content Security Policy.
- [DEPLOYMENT.md](file:///f:/project/mermaid/DEPLOYMENT.md) – Production deployment runbooks, healthcheck endpoints, and Bun Docker guide.

---

## 📄 License
MIT License. Open-source developer tool.
"# mermaid-studio" 
