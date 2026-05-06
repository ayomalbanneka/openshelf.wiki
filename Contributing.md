# 🤝 Contributing Guide

Thanks for your interest in contributing to OpenShelf! This guide covers everything you need to get started.

---

## Before You Start

1. Read the [[Project Overview](https://github.com/ayomalbanneka/openshelf/wiki/Project-Overview)](./Project-Overview) to understand what OpenShelf is
2. Set up your local environment via the [[Local Development Setup](https://github.com/ayomalbanneka/openshelf/wiki/Local-Development-Setup)](./Local-Development-Setup) guide
3. Browse [[open issues](https://github.com/ayomalbanneka/openshelf/issues)](https://github.com/ayomalbanneka/openshelf/issues) — look for `good first issue` or `help wanted` labels
4. Check the [[Roadmap](https://github.com/ayomalbanneka/openshelf/wiki/Roadmap)](./Roadmap) to see what's planned

---

## How to Contribute

### 1. Find or Create an Issue

- Pick an existing issue, or open a new one using the correct template
- Comment on the issue to let maintainers know you're working on it
- Wait for it to be assigned or acknowledged before starting work

### 2. Fork & Branch

If you're an external contributor:
```bash
gh repo fork YOUR_USERNAME/openshelf --clone
cd openshelf
git checkout develop
git checkout -b feature/issue-<N>-your-feature
```

If you're a collaborator:
```bash
git checkout develop
git pull origin develop
git checkout -b feature/issue-<N>-your-feature
```

### 3. Make Your Changes

- Follow the [[Coding Standards](https://github.com/ayomalbanneka/openshelf/wiki/Coding-Standards)](./Coding-Standards)
- Keep commits small and focused
- Use [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org) for commit messages
- Write or update tests where applicable

### 4. Open a Pull Request

- Target `develop` (never `main` unless it's a hotfix)
- Fill in the PR template completely
- Link the related issue with `Closes #N`
- Keep PRs focused — one feature or fix per PR

### 5. Review Process

- A maintainer will review your PR within a few days
- Address feedback with new commits (don't force-push during review)
- Once approved, the maintainer will merge it

---

## What Makes a Good PR

- ✅ Clearly describes what changed and why
- ✅ Includes test steps the reviewer can follow
- ✅ Doesn't introduce unrelated changes
- ✅ Passes all CI checks
- ✅ No secrets or hardcoded credentials

---

## What We Won't Accept

- PRs without a linked issue (except trivial typos)
- PRs targeting `main` from non-hotfix branches
- Code that breaks existing tests without justification
- Dependencies added without discussion

---

## Code of Conduct

Be respectful and constructive. OpenShelf is an open and welcoming project. Harassment, discrimination, or abusive behaviour will not be tolerated.

---

## Questions?

Open a thread in [[GitHub Discussions](https://github.com/ayomalbanneka/openshelf/discussions)](https://github.com/YOUR_USERNAME/openshelf/discussions) — don't open an issue for questions.