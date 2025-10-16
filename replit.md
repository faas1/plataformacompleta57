# ExecutiveAI Pro - Plataforma SaaS de IA para Negócios

## Overview
ExecutiveAI Pro is a SaaS platform for businesses, integrating a CRM/Management system and a Billing Platform. Its purpose is to provide comprehensive business analysis, client management, financial tracking, and automation. Key capabilities include an executive dashboard, Google Calendar sync, a Notion-style workspace, secure JWT authentication with multi-tenancy, and Open Banking integration via Pluggy.ai. The platform offers financial dashboards, expense analysis, and a dual-write system for attachments ensuring data redundancy and offline functionality. The project aims for a 0-credit setup and export for Replit users.

## Recent Changes
**Date: October 16, 2025 - Redis Connection Fix + URL Auto-Cleanup**
**Correção de Conexão Redis - IMPLEMENTADO ✅**

Sistema de limpeza automática de URL do Redis para corrigir erro de conexão:

**Problema identificado:**
- Usuários colavam o comando CLI completo do Upstash (`redis-cli --tls -u redis://...`)
- Isso causava erro: "Connection is closed" porque a URL tinha prefixos inválidos
- A string era salva com `%20--tls%20-u%20` codificado em URL

**Solução implementada:**
- ✅ Validação e limpeza automática da URL antes de salvar
- ✅ Extração automática da URL válida do comando CLI
- ✅ Validação de formato (deve começar com `redis://` ou `rediss://`)
- ✅ Mensagem de log quando URL é limpa automaticamente
- ✅ Guia completo criado: `COMO_CONFIGURAR_REDIS.md`

**Como usar agora:**
1. Pode colar a URL completa OU o comando CLI do Upstash
2. Sistema detecta e limpa automaticamente
3. Salva apenas a URL válida
4. Teste de conexão funciona perfeitamente

**Date: October 16, 2025 - Terminal User Creation System + GitHub Import Setup**
**Sistema de Criação de Usuários via Terminal - IMPLEMENTADO ✅**

Sistema simplificado para criar usuários administradores via terminal, sem gastar créditos:

**Scripts criados:**
- ✅ `criar-usuario.js` - Script interativo Node.js para criar usuários
- ✅ `criar-usuario-rapido.sh` - Script bash para criação rápida via linha de comando
- ✅ `GUIA_CRIAR_USUARIOS.md` - Guia completo em português

**Como usar:**
```bash
# Opção 1: Interativo
node criar-usuario.js

# Opção 2: Linha de comando
bash criar-usuario-rapido.sh "email@exemplo.com" "senha123" "Nome Completo" "Empresa"
```

**Funcionalidades:**
- ✅ Cria usuários com hash bcrypt (seguro)
- ✅ Gera arquivo .env automaticamente
- ✅ Funciona imediatamente após criação
- ✅ Zero créditos gastos
- ✅ Compatível com a tela de login NEXUS Intelligence

**Usuário atual configurado:**
- Email: admin@nexus.com
- Senha: nexus2025
- Nome: Administrador NEXUS
- Empresa: NEXUS Intelligence

**Date: October 16, 2025 - Fresh GitHub Import to Replit**
**Importação e Configuração Completa - FINALIZADO ✅**

Projeto ExecutiveAI Pro importado do GitHub e configurado no ambiente Replit:

1. **Dependências:** 721 pacotes npm instalados (React 18, Vite 5, Express 5, Drizzle ORM)
2. **Database:** PostgreSQL via Helium configurado e schema aplicado
3. **Vite:** Configurado para proxy Replit (allowedHosts: true, HMR com WSS)
4. **Workflow:** "Dev Server" rodando na porta 5000
5. **Deployment:** Configurado para VM (build + run commands)
6. **Autenticação:** Sistema simples via .env funcionando

**Date: October 16, 2025 - PWA Implementation**
**Progressive Web App (PWA) - COMPLETO ✅**

PWA (Progressive Web App) implementado com sucesso, permitindo que usuários instalem o Nexus Intelligence como aplicativo nativo:

**Arquivos PWA criados:**
- ✅ `public/manifest.json` - Configuração do PWA (nome, ícones, cores, tema dark)
- ✅ `public/service-worker.js` - Service Worker com estratégia de cache offline robusta
- ✅ `public/install-pwa.js` - Script de detecção e instalação do PWA
- ✅ `public/icons/` - 8 ícones PWA (72x72 até 512x512) usando logo Nexus Intelligence

**Funcionalidades:**
- ✅ Botão "📱 Instalar Aplicativo" dourado aparece automaticamente no canto inferior direito
- ✅ Funciona 100% offline após primeiro carregamento (cache-first para assets, network-first para APIs)
- ✅ Instalável em desktop (Chrome/Edge), Android (Chrome) e iOS (Safari)
- ✅ App standalone sem barra de navegação do browser
- ✅ Tema dark (#1a202c) com ícone Nexus Intelligence
- ✅ Compatível com Vite dev e production build
- ✅ Service Worker registra apenas em produção para evitar conflitos com HMR

**Como instalar:**
- **Desktop:** Clicar no botão dourado "Instalar Aplicativo" ou ícone na barra de endereços
- **Android:** Abrir no Chrome → Menu (⋮) → "Instalar aplicativo"
- **iOS:** Safari → Compartilhar (↑) → "Adicionar à Tela de Início"

**Estratégia de cache:**
- Precache: '/', '/index.html', '/manifest.json'
- Cache-first: Assets estáticos (/assets/*, /icons/*, JS, CSS, imagens, fonts)
- Network-first: APIs (/api/*)
- Fallback offline para navegação

**Date: October 16, 2025**
**Sistema de Autenticação Multi-tenant Implementado - COMPLETO ✅**

Sistema de autenticação multi-tenant totalmente funcional implementado e aprovado pelo architect:
- ✅ Backend com Supabase Owner para autenticação centralizada
- ✅ Middleware de proteção (401 JSON para APIs, 302 redirect para páginas)
- ✅ Rotas /api/auth/* (login, logout, check-session, user-info)
- ✅ Página de login com design premium NEXUS (dark theme + dourado)
- ✅ Express-session com cookies httpOnly
- ✅ ProtectedRoute aplicado em todas as rotas
- ✅ AuthContext integrado com backend
- ✅ SQL schema completo (admins, sessoes, logs_acesso)
- ✅ Sistema multi-tenant: cada cliente pode ter seu próprio Supabase
- ✅ Senhas criptografadas com bcrypt

**IMPORTANTE:** Execute o SQL em `server/sql/auth-schema.sql` no seu Supabase antes de usar!

**Date: October 16, 2025 - Latest GitHub Import to Replit + Supabase Auth Setup**
**Fresh GitHub Import Setup - COMPLETE ✅**
**Multi-tenant Authentication - CONFIGURED ✅**

Successfully imported and configured the ExecutiveAI Pro project in the Replit environment from GitHub with full authentication system:

1. **Dependencies Installed:** All npm packages (721 packages) installed successfully including React 18, Vite 5, Express 5, Drizzle ORM, and complete Radix UI component library.

2. **Database Setup:** 
   - PostgreSQL configured via Helium (DATABASE_URL: postgresql://postgres:password@helium/heliumdb)
   - Drizzle schema pushed successfully with `npm run db:push`

3. **Vite Configuration:** Properly configured for Replit proxy environment:
   - Host set to `0.0.0.0` on port 5000 (required for Replit)
   - `allowedHosts: true` for iframe proxy compatibility (critical)
   - HMR configured with WSS protocol and REPLIT_DEV_DOMAIN
   - Service Worker registered for PWA functionality

4. **Development Workflow:** "Dev Server" workflow running successfully:
   - Command: `bash start.sh`
   - Port: 5000 (only non-firewalled port)
   - Integrates Express backend with Vite dev server via middleware
   - Hot Module Replacement (HMR) working correctly

5. **Deployment Configuration:** Set up for VM deployment (stateful application):
   - Build: `npm run build`
   - Run: `npm start`
   - Target: VM (maintains server state for background jobs)

6. **Supabase Authentication Configured:**
   - ✅ REACT_APP_SUPABASE_URL configured in Secrets
   - ✅ REACT_APP_SUPABASE_ANON_KEY configured in Secrets
   - ✅ Multi-tenant authentication system enabled
   - ✅ Supabase URL: https://zccgnrikkdhzwzupnmyy.supabase.co
   - ⏳ **Next Step:** Execute SQL schema in Supabase (see COMO_CRIAR_ADMIN_E_LOGAR.md)

7. **Application Status:** Server running successfully with:
   - ✅ Login page with NEXUS branding and premium dark theme
   - ✅ Multi-tenant authentication enabled (Supabase connected)
   - ✅ Background job queues initialized (emails, analytics, notifications, data-processing)
   - ✅ Rate limiting and API protection active
   - ✅ Service Worker registered for offline support
   - ✅ Limit monitoring active (Redis, Supabase bandwidth tracking)

8. **Git Configuration:** Created `.gitignore` for Node.js/React project excluding node_modules, dist, .env files, and temporary credentials.

**Authentication Setup - Next Steps:**
1. Execute SQL in Supabase: `server/sql/auth-schema.sql` creates tables (admins, sessoes, logs_acesso)
2. Create admin user or use test admin: admin@teste.com / senha123
3. Login with created credentials
4. See detailed guide: `COMO_CRIAR_ADMIN_E_LOGAR.md`

**Alternative Setup Files Created:**
- `INSTRUCOES_SUPABASE.md` - Quick setup instructions
- `COMO_CRIAR_ADMIN_E_LOGAR.md` - Complete step-by-step guide with SQL examples

**Authentication System Features:**
- 🔐 Bcrypt password hashing (10 rounds)
- 📝 Session management with Express-session
- 📊 Access logs in Supabase (logs_acesso table)
- ⏰ 24-hour session expiration
- 🔄 Multi-tenant support (each admin can have own Supabase)
- 🛡️ Protected routes with middleware (401/302 responses)

**Date: October 16, 2025 - Latest Update**
**Fresh GitHub Import to Replit - COMPLETED ✅**

Successfully imported and configured the ExecutiveAI Pro project in the Replit environment:

1. **Dependencies Installed:** All npm packages (721 total) installed successfully including React 18, Vite 5, Express 5, Drizzle ORM, and complete UI component library.

2. **Database Setup:** 
   - PostgreSQL database connected via Helium (DATABASE_URL: postgresql://postgres:password@helium/heliumdb)
   - Database schema pushed successfully with `npm run db:push`
   - All tables created (pluggy_config, pluggy_items, cached_transactions, workspace tables, etc.)

3. **Vite Configuration:** Properly configured for Replit proxy environment:
   - Host: `0.0.0.0` on port 5000 (required for Replit)
   - `allowedHosts: true` for iframe proxy compatibility (CRITICAL)
   - HMR configured with WSS protocol and REPLIT_DEV_DOMAIN

4. **Workflow Configuration:** "Dev Server" running successfully:
   - Command: `npm run dev` (runs `bash start.sh`)
   - Port: 5000 (only non-firewalled port)
   - Integrates Express backend with Vite dev middleware
   - Hot Module Replacement (HMR) working correctly

5. **Deployment Configuration:** VM deployment configured:
   - Build: `npm run build`
   - Run: `npm start`
   - Target: VM (stateful application for background jobs)

6. **Application Status:** Server running successfully:
   - ✅ Login page displaying with NEXUS Intelligence branding
   - ✅ Premium dark theme with gold accents working
   - ✅ Multi-tenant authentication ready (optional Supabase config)
   - ✅ Background job queues initialized
   - ✅ Service Worker registered for PWA functionality
   - ⚠️ Running in "open access mode" (Supabase credentials optional)

7. **Git Configuration:** `.gitignore` created for Node.js/React project excluding node_modules, dist, .env files, and build artifacts.

**Optional Configuration (via UI):**
- Supabase credentials can be configured at `/configuracoes`
- Pluggy.ai credentials at `/faturamento` → Configurações
- Google Calendar OAuth at `/configuracoes`
- Redis, Sentry, and other optimization services via Settings UI

**Default Login Credentials:**
- Email: admin@empresa.com
- Password: 123456

## User Preferences
I prefer iterative development, so please ask before making major architectural changes or decisions. I appreciate clear and concise communication. When providing explanations, focus on the "why" behind a decision, not just the "what." I prefer to use direct shell commands for setup rather than relying on automated agent setups in platforms like Replit. Ensure that any credentials or sensitive information are handled securely and configured directly within the application's interface, rather than hardcoding or using platform-specific secret management that might hinder portability. Do not make changes to the `.git` folder or attempt to fix `git index.lock` issues without explicit instructions.

## System Architecture
The platform comprises two integrated systems:
1.  **ExecutiveAI Pro (CRM/Management):** Features an executive dashboard for business analysis, Google Calendar synchronization, a Notion-style workspace, and JWT-based multi-tenant authentication.
2.  **Plataforma de Faturamento (Billing Platform):** Integrates with Pluggy.ai for Open Banking, offering financial dashboards, expense analysis, and a dual-write mechanism for attachment uploads to both local and cloud databases.

**Technical Implementations and Design:**
*   **Frontend:** React-based application (`src/`).
*   **Backend:** Express.js server (`server/`).
*   **Shared Code:** Common utilities and Drizzle schema (`shared/`).
*   **UI/UX:** Premium dark theme with consistent dark header backgrounds and the Nexus logo.
*   **Database ORM:** Drizzle ORM for schema definition and interactions.
*   **Module Bundler:** Vite for development with HMR configured for Replit.
*   **Deployment:** Configured for Replit VM using `npm run build` and `npm start`.
*   **Security:** AES-256-GCM encryption for credentials and SQL-level `gen_random_uuid()` for UUID generation.
*   **Multi-tenant Authentication:** Express-session based authentication system with:
    *   Centralized login via Supabase Owner (stores all client credentials)
    *   Each client can have their own Supabase instance for data isolation
    *   Protected routes (backend returns 401 JSON for APIs, 302 for pages)
    *   Bcrypt password hashing (10 rounds)
    *   Access logs and session management
    *   HttpOnly cookies for session security
*   **Onboarding:** Interactive tour system using `react-joyride` with centralized state management (TourManager), premium dark/gold styling, covering 7 main pages with auto-start and manual trigger.
*   **Dual-Write Architecture:** Ensures data redundancy for attachments by simultaneously saving to local PostgreSQL and Supabase.
*   **Performance Optimizations:**
    *   **Redis Cache System:** Distributed caching with Upstash Redis and memory fallback for reduced database queries.
    *   **Rate Limiting & DDoS Protection:** API rate limiting and slow-down middleware for stability.
    *   **Background Job Queue System:** Asynchronous processing for emails, analytics, notifications, and data processing.
    *   **Optimized Query Builder:** Intelligent query optimization with automatic caching and connection pooling.
*   **Monitoring & Observability:**
    *   **Sentry Error Tracking:** Real-time error tracking and performance monitoring for both frontend and backend.
    *   **Email Service Integration:** Reliable transactional email delivery via Resend.
    *   **CDN & Edge Protection:** Cloudflare integration for content delivery and DDoS protection.
    *   **Logging & Uptime Monitoring:** Centralized logging and uptime monitoring via Better Stack/Logtail.
*   **Frontend Optimizations:** Service Worker for offline support (PWA), lazy loading, and code splitting.
*   **Database Schema:** Utilizes PostgreSQL (local for billing data, Supabase for workspace/CRM/redundancy). Specific tables for configurations of optimization services (e.g., `redis_config`, `sentry_config`). All optimization services are configurable via the application's Settings UI.

## External Dependencies
*   **PostgreSQL:** Primary database for billing platform, local data, and local caching.
*   **Supabase:** External PostgreSQL database for Workspace, CRM, client data, and redundant attachment storage.
*   **Pluggy.ai:** Open Banking API for financial data integration.
*   **Google Calendar API:** For event and meeting synchronization.
*   **Upstash Redis:** Distributed caching service.
*   **Sentry:** Error tracking and performance monitoring.
*   **Resend:** Transactional email service.
*   **Cloudflare:** CDN and DDoS protection.
*   **Better Stack/Logtail:** Centralized logging and uptime monitoring.
*   **N8N Webhook:** Optional integration for automation workflows.