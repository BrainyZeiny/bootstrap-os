# Windows Setup — Full Dependency Install

Windows requires WSL2 (Windows Subsystem for Linux) first. Everything else runs inside WSL.
Cursor is the one exception — it installs on Windows but auto-connects to your WSL environment.

**Expect one Windows restart** when WSL2 installs.

---

## 1. WSL2 + Ubuntu (CRITICAL FIRST STEP)

Open PowerShell as Administrator:

```powershell
wsl --install
```

Restart Windows when prompted.

After restart, open WSL (Ubuntu) from the Start menu. Set your username and password.

```bash
wsl --version
```

All remaining steps run inside the WSL/Ubuntu terminal.

---

## 2. Node.js + npm (inside WSL)

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version
npm --version
```

Both must print version numbers.

---

## 3. TypeScript (inside WSL, global)

```bash
npm install -g typescript
tsc --version
```

---

## 4. Git (inside WSL)

```bash
sudo apt-get install -y git
git --version
```

---

## 5. Cursor (Windows application)

Download from https://cursor.sh and install as a normal Windows application.

Open Cursor. It detects WSL automatically and connects to your Ubuntu environment. Verify by
opening a terminal inside Cursor — it should show a Linux prompt.

---

## 6. GitHub SSH key (inside WSL)

```bash
# Generate key
ssh-keygen -t ed25519 -C "your@email.com"

# Print public key
cat ~/.ssh/id_ed25519.pub
```

Go to github.com → Settings → SSH and GPG keys → New SSH key. Paste the public key.

```bash
# Verify connection
ssh -T git@github.com
# Expected: "Hi username! You've successfully authenticated..."
```

---

## 7. Claude Code CLI (inside WSL)

Follow install instructions at claude.ai/code or run inside WSL:

```bash
claude --version
```

---

## Verification checklist (all inside WSL)

```bash
node --version
npm --version
tsc --version
git --version
claude --version
ssh -T git@github.com
```

Every command must succeed. Run them in order and fix any failures before moving on.
