# Git101

Practice material for the Git/GitHub crash course (ITPSS). In the workshop you build **your own** space-shooter repo from zero — commit like a pro, release like a robot.

## 👉 BEFORE THE WORKSHOP: install the tools

Install these, one by one (next-next-finish, then verify):

| Tool | Why | Link |
|------|-----|------|
| Git | commits, branches, the whole workshop | https://git-scm.com/downloads |
| Node.js (**LTS**) | handy for later segments | https://nodejs.org/en |
| VS Code | editor + conflict resolution | https://code.visualstudio.com/download |
| Homebrew — **Mac only** | package manager IT folks may already have it | https://brew.sh |

Then tell Git who you are (shown on every commit you make in the workshop) — in a terminal:
```
git config --global user.name  "Your Name"
git config --global user.email "your.email@itpss.com.bn"   # same email as your GitHub account
```

Verify everything: `git --version` · `node --version` · `npm --version` — all three should print numbers.

## 👉 STILL YOU (browser — no script can do these):

1. **GitHub account** → https://github.com/join
2. **In-house AI tool** → ask IT for the installer.

## Rules of the repo

1. Write commit messages in [Conventional Commits](https://www.conventionalcommits.org) format — the release robot **reads** them: `fix:` → patch, `feat:` → minor, `feat!:` / `BREAKING CHANGE:` → major. `docs:` and `chore:` never bump (on purpose).
2. Pushing to `main` runs `semantic-release` on GitHub's servers. Watch **Actions** and **Releases**.
3. The robots run on GitHub runners — nothing to `npm install` on your laptop. The handout (`git101-robot`) only contains `.github/workflows`, `package.json`, and `package-lock.json`.
