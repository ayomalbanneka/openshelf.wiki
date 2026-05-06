<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 Environment Variables</h1>
<p>All variables are required unless marked <strong>optional</strong>.</p>
<hr>
<h2>Backend — <code>backend/.env</code></h2>
<h3>Database</h3>

Variable | Example | Description
-- | -- | --
DATABASE_URL | postgresql://postgres:password@localhost:5432/openshelf | Full PostgreSQL connection string


<hr>
<h2>Example <code>.env</code> Files</h2>
<h3><code>backend/.env.example</code></h3>
<pre><code class="language-env"># Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/openshelf

# Auth
JWT_SECRET=change-me-in-production
JWT_REFRESH_SECRET=change-me-refresh-in-production
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Storage
STORAGE_PROVIDER=minio
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=openshelf
MINIO_USE_SSL=false

# R2 (production only)
# R2_ACCOUNT_ID=
# R2_ACCESS_KEY_ID=
# R2_SECRET_ACCESS_KEY=
# R2_BUCKET=openshelf

# Server
PORT=4000
NODE_ENV=development
CORS_ORIGIN=http://localhost:3000
</code></pre>
<h3><code>frontend/.env.example</code></h3>
<pre><code class="language-env">NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_APP_URL=http://localhost:3000
</code></pre>
<hr>
<blockquote>
<p>⚠️ <strong>Never commit real <code>.env</code> files.</strong> Both <code>.env</code> and <code>.env.local</code> are in <code>.gitignore</code>.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>