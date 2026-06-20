# Mac Setup — Full Dependency Install

Install in this exact order. Verify each before moving on.

---

## 1. Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew --version
```

---

## 2. Node.js + npm

```bash
brew install node
node --version
npm --version
```

Both must print version numbers.

---

## 3. TypeScript (global)

```bash
npm install -g typescript
tsc --version
```

---

## 4. Git

```bash
brew install git
git --version
```

---

## 5. Cursor

Download from https://cursor.sh and install. Open it once to confirm it launches.

---

## 6. GitHub SSH key

```bash
# Generate key (accept default path, add a passphrase if you want)
ssh-keygen -t ed25519 -C "your@email.com"

# Copy public key to clipboard
cat ~/.ssh/id_ed25519.pub
```

Go to github.com → Settings → SSH and GPG keys → New SSH key. Paste the public key.

```bash
# Verify connection
ssh -T git@github.com
# Expected: "Hi username! You've successfully authenticated..."
```

---

## 7. Claude Code CLI

Follow the install instructions at claude.ai/code or run:

```bash
claude --version
```

If not installed, the site will provide the install command for your platform.

---

## Verification checklist

```bash
brew --version       # Homebrew
node --version       # Node.js
npm --version        # npm
tsc --version        # TypeScript
git --version        # Git
claude --version     # Claude Code CLI
ssh -T git@github.com  # GitHub SSH
```

Every command must succeed before moving to the next setup step.
