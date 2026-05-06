<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌿 Git Flow &amp; Branching Strategy</h1>
<p>OpenShelf follows a <strong>Git Flow</strong> branching model with branch protection on <code>main</code> and <code>develop</code>.</p>
<hr>
<h2>Branch Structure</h2>
<pre><code>main          ← production-ready code only
│
develop       ← integration branch, all features merge here first
│
├── feature/issue-42-reading-clubs
├── feature/issue-55-full-text-search
├── fix/issue-61-r2-presigned-url
└── hotfix/critical-auth-bypass     ← merges directly into main
</code></pre>
<hr>
<h2>Branch Types</h2>

Branch | Pattern | Merges Into | Description
-- | -- | -- | --
main | — | — | Production. Protected.
develop | — | main (via release) | Integration. Protected.
Feature | feature/issue-<N>-short-name | develop | New features
Bug fix | fix/issue-<N>-short-name | develop | Non-critical bug fixes
Hotfix | hotfix/<short-name> | main + develop | Critical production fixes
Release | release/<version> | main + develop | Release preparation


<hr>
<h2>Day-to-Day Workflow</h2>
<h3>Starting a new feature</h3>
<pre><code class="language-bash">git checkout develop
git pull origin develop
git checkout -b feature/issue-42-reading-clubs
</code></pre>
<h3>Committing work</h3>
<p>Follow <strong>Conventional Commits</strong>:</p>
<pre><code class="language-bash">git commit -m "feat(clubs): add create reading club endpoint"
git commit -m "fix(auth): handle expired refresh token edge case"
git commit -m "chore(deps): update Prisma to 7.1"
</code></pre>
<p><strong>Commit types:</strong> <code>feat</code> · <code>fix</code> · <code>chore</code> · <code>docs</code> · <code>refactor</code> · <code>test</code> · <code>ci</code> · <code>style</code> · <code>perf</code></p>
<h3>Opening a PR</h3>
<ol>
<li>Push your branch: <code>git push origin feature/issue-42-reading-clubs</code></li>
<li>Open a PR on GitHub targeting <strong><code>develop</code></strong></li>
<li>Fill in the PR template (type, test steps, checklist)</li>
<li>Link the issue: <code>Closes #42</code> in the description</li>
<li>Request a review</li>
</ol>
<h3>After merge</h3>
<p>Your branch is <strong>automatically deleted</strong> by the <code>branch-automation.yml</code> workflow after the PR merges.</p>
<hr>
<h2>Branch Protection Rules</h2>
<h3><code>main</code></h3>
<ul>
<li>✅ Require PR before merging</li>
<li>✅ Require at least 1 approval</li>
<li>✅ Dismiss stale reviews on new commits</li>
<li>✅ Require status checks to pass</li>
<li>❌ No direct pushes (except hotfixes via PR)</li>
</ul>
<h3><code>develop</code></h3>
<ul>
<li>✅ Require PR before merging</li>
<li>✅ Require status checks to pass</li>
<li>❌ No direct pushes</li>
</ul>
<hr>
<h2>Hotfix Flow</h2>
<p>For critical production bugs only:</p>
<pre><code class="language-bash">git checkout main
git pull origin main
git checkout -b hotfix/critical-auth-bypass

# ... fix the bug ...

git commit -m "fix(auth): patch JWT bypass vulnerability"
git push origin hotfix/critical-auth-bypass
</code></pre>
<p>Open <strong>two PRs</strong>: one targeting <code>main</code>, one targeting <code>develop</code>.</p></body></html><!--EndFragment-->
</body>
</html>