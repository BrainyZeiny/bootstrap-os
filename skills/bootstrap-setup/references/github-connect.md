# Connecting a Project to GitHub + Vercel

Every project you build connects to GitHub. GitHub is the source of truth for your code and the
trigger for Vercel deployments.

---

## 1. Initialize git in your project

```bash
# Inside your project folder (not inside bootstrap-os)
git init -b main
```

Create a `.gitignore` file:

```
node_modules/
.env
.env.local
.env*.local
.next/
logs/
*.log
.DS_Store
```

```bash
git add .
git commit -m "initial commit"
```

---

## 2. Create the GitHub repository

Go to github.com → click the "+" → New repository.

- Name: your project name (kebab-case, e.g. `my-app`)
- Visibility: Private (while building) or Public (when ready to share)
- Do NOT initialize with README or .gitignore (you already have them)
- Click Create repository

---

## 3. Connect local project to GitHub

```bash
git remote add origin git@github.com:YOUR_USERNAME/YOUR_PROJECT.git
git push -u origin main
```

Verify the files appear on github.com.

---

## 4. Connect GitHub to Vercel

1. Go to vercel.com
2. Sign in with GitHub
3. Click "Add New Project"
4. Select your repository
5. Vercel detects Next.js automatically — do not change the build settings
6. Add environment variables before deploying:
   - `NEXT_PUBLIC_HASURA_ENDPOINT` — your Hasura GraphQL endpoint URL
   - `HASURA_ADMIN_SECRET` — your Hasura admin secret
   - `DATABASE_URL` — your Turso database URL (for server-side connections)
7. Click Deploy

Vercel gives you a URL immediately. From this point forward, every push to `main` triggers an
automatic deployment to that URL.

---

## 5. The deploy pipeline

```
Local development (localhost:3000)
         |
         | npm run dev — test here
         |
    Push to GitHub (git push origin main)
         |
         | Vercel detects push automatically
         |
    Production deployment (your-app.vercel.app)
```

**Rule:** Only push tested code to `main`. Production is live. Real users. Real data.
