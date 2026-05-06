<html>
<body>
<!--StartFragment--><html><head></head><body><h1>💻 Local Development Setup</h1>
<h2>Prerequisites</h2>

Tool | Version | Purpose
-- | -- | --
Node.js | 20+ | Frontend & backend runtime
Docker Desktop | Latest | PostgreSQL + MinIO via Compose
Git | Any | Version control
pnpm / npm | Latest | Package management


<hr>
<h2>1. Clone the Repository</h2>
<pre><code class="language-bash">git clone https://github.com/YOUR_USERNAME/openshelf.git
cd openshelf
git checkout develop
</code></pre>
<hr>
<h2>2. Environment Variables</h2>
<p>Copy the example env files:</p>
<pre><code class="language-bash"># Backend
cp backend/.env.example backend/.env

# Frontend
cp frontend/.env.example frontend/.env.local
</code></pre>
<p>See <a href="https://claude.ai/chat/Environment-Variables">Environment Variables</a> for a full reference of every variable.</p>
<hr>
<h2>3. Start Docker Services</h2>
<pre><code class="language-bash">docker compose up -d
</code></pre>
<p>This starts:</p>
<ul>
<li><strong>PostgreSQL</strong> on <code>localhost:5432</code></li>
<li><strong>MinIO</strong> on <code>localhost:9000</code> (console at <code>localhost:9001</code>)</li>
</ul>
<p>Verify containers are running:</p>
<pre><code class="language-bash">docker compose ps
</code></pre>
<hr>
<h2>4. Backend Setup</h2>
<pre><code class="language-bash">cd backend
npm install

# Run Prisma migrations
npx prisma migrate dev

# Seed the database (optional)
npx prisma db seed

# Start the dev server
npm run dev
</code></pre>
<p>Backend runs at <strong>http://localhost:4000</strong></p>
<hr>
<h2>5. Frontend Setup</h2>
<pre><code class="language-bash">cd frontend
npm install
npm run dev
</code></pre>
<p>Frontend runs at <strong>http://localhost:3000</strong></p>
<hr>
<h2>6. MinIO Setup</h2>
<ol>
<li>Open the MinIO console at <strong>http://localhost:9001</strong></li>
<li>Log in with the credentials from your <code>.env</code> file</li>
<li>Create a bucket named <code>openshelf</code> (or whatever <code>MINIO_BUCKET</code> is set to)</li>
<li>Set the bucket policy to <strong>public</strong> (for read access)</li>
</ol>
<hr>
<h2>Common Commands</h2>
<pre><code class="language-bash"># View logs
docker compose logs -f

# Reset the database
npx prisma migrate reset

# Open Prisma Studio (DB GUI)
npx prisma studio

# Regenerate Prisma client after schema changes
npx prisma generate
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Zustand hydration errors on first load</strong>
Make sure you're using the <code>useStore</code> hook with the hydration-safe pattern — see <code>stores/</code> for the correct implementation.</p>
<p><strong><code>searchParams</code> errors in Next.js 15</strong>
<code>searchParams</code> must be <code>await</code>-ed in server components. Never access it synchronously.</p>
<p><strong>Prisma seed fails</strong>
Ensure you're using <code>@prisma/adapter-pg</code> throughout — plain <code>pg</code> driver won't work with Prisma 7 in this setup.</p>
<p><strong>Docker service name conflicts</strong>
If you renamed services in <code>docker-compose.yml</code>, make sure <code>DATABASE_URL</code> in <code>.env</code> matches the new service name.</p></body></html><!--EndFragment-->
</body>
</html># 💻 Local Development Setup

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 20+ | Frontend & backend runtime |
| Docker Desktop | Latest | PostgreSQL + MinIO via Compose |
| Git | Any | Version control |
| pnpm / npm | Latest | Package management |

---

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/openshelf.git
cd openshelf
git checkout develop
```

---

## 2. Environment Variables

Copy the example env files:

```bash
# Backend
cp backend/.env.example backend/.env

# Frontend
cp frontend/.env.example frontend/.env.local
```

See [[Environment Variables](README LINK)](./Environment-Variables) for a full reference of every variable.

---

## 3. Start Docker Services

```bash
docker compose up -d
```

This starts:
- **PostgreSQL** on `localhost:5432`
- **MinIO** on `localhost:9000` (console at `localhost:9001`)

Verify containers are running:
```bash
docker compose ps
```

---

## 4. Backend Setup

```bash
cd backend
npm install

# Run Prisma migrations
npx prisma migrate dev

# Seed the database (optional)
npx prisma db seed

# Start the dev server
npm run dev
```

Backend runs at **http://localhost:4000**

---

## 5. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at **http://localhost:3000**

---

## 6. MinIO Setup

1. Open the MinIO console at **http://localhost:9001**
2. Log in with the credentials from your `.env` file
3. Create a bucket named `openshelf` (or whatever `MINIO_BUCKET` is set to)
4. Set the bucket policy to **public** (for read access)

---

## Common Commands

```bash
# View logs
docker compose logs -f

# Reset the database
npx prisma migrate reset

# Open Prisma Studio (DB GUI)
npx prisma studio

# Regenerate Prisma client after schema changes
npx prisma generate
```

---

## Troubleshooting

**Zustand hydration errors on first load**
Make sure you're using the `useStore` hook with the hydration-safe pattern — see `stores/` for the correct implementation.

**`searchParams` errors in Next.js 15**
`searchParams` must be `await`-ed in server components. Never access it synchronously.

**Prisma seed fails**
Ensure you're using `@prisma/adapter-pg` throughout — plain `pg` driver won't work with Prisma 7 in this setup.

**Docker service name conflicts**
If you renamed services in `docker-compose.yml`, make sure `DATABASE_URL` in `.env` matches the new service name.