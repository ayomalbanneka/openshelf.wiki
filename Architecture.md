<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏗️ Architecture</h1>
<h2>High-Level Overview</h2>
<pre><code>┌─────────────────────────────────────────────┐
│                  Client                      │
│         Next.js 15 (App Router)              │
│         TailwindCSS  ·  Zustand              │
└────────────────────┬────────────────────────┘
                     │ HTTP / REST
┌────────────────────▼────────────────────────┐
│               Backend API                    │
│            Express.js + Prisma 7             │
│         JWT Auth  ·  File Compression        │
└──────┬─────────────────────────┬────────────┘
       │                         │
┌──────▼──────┐         ┌────────▼────────────┐
│  PostgreSQL  │         │  Object Storage      │
│  (Database)  │         │  MinIO (dev)         │
│  Full-Text   │         │  Cloudflare R2 (prod)│
│  Search      │         └─────────────────────┘
└─────────────┘
</code></pre>
<hr>
<h2>Frontend — Next.js 15</h2>
<ul>
<li><strong>App Router</strong> with server and client components</li>
<li><strong>Zustand</strong> for global client state (auth, UI)</li>
<li><strong>TailwindCSS</strong> for styling</li>
<li><code>searchParams</code> handled as async (Next.js 15 requirement)</li>
<li>Hydration-safe Zustand store pattern to avoid race conditions</li>
</ul>
<p><strong>Key directories:</strong></p>
<pre><code>frontend/
├── app/               # App Router pages &amp; layouts
├── components/        # Reusable UI components
├── stores/            # Zustand stores
├── lib/               # Utility functions, API clients
└── public/            # Static assets
</code></pre>
<hr>
<h2>Backend — Express.js + Prisma</h2>
<ul>
<li>RESTful API with Express.js</li>
<li><strong>Prisma 7</strong> ORM with <code>@prisma/adapter-pg</code> driver adapter</li>
<li>File compression before upload: <code>sharp</code> (images), <code>ghostscript</code> (PDFs)</li>
<li>Environment-variable-driven storage: same code, different provider in dev vs prod</li>
</ul>
<p><strong>Key directories:</strong></p>
<pre><code>backend/
├── src/
│   ├── routes/        # Express route handlers
│   ├── middleware/     # Auth, error handling, validation
│   ├── services/       # Business logic
│   ├── storage/        # MinIO / R2 abstraction layer
│   └── lib/            # Prisma client, utilities
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
└── docker-compose.yml
</code></pre>
<hr>
<h2>Database — PostgreSQL</h2>
<ul>
<li>Primary datastore for all application data</li>
<li><strong>Full-text search</strong> using <code>tsvector</code> / <code>tsquery</code> (Phase 5)</li>
<li>Schema managed entirely through Prisma migrations</li>
</ul>
<hr>
<h2>Storage</h2>

Environment | Provider | Config
-- | -- | --
Development | MinIO (local Docker) | STORAGE_PROVIDER=minio
Production | Cloudflare R2 | STORAGE_PROVIDER=r2


<p>The storage abstraction layer reads <code>STORAGE_PROVIDER</code> at runtime — no code changes needed between environments.</p>
<hr>
<h2>Auth Flow</h2>
<pre><code>Client → POST /auth/login
       ← JWT access token + refresh token
Client → Bearer token on all protected routes
Backend → Verify JWT → attach user to request
</code></pre></body></html><!--EndFragment-->
</body>
</html>