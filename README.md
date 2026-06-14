# Oracle DBA1 Reference Site

Personal reference site for Oracle DBA1 — built with MkDocs Material (dark theme), auto-deployed to GitHub Pages.

## 🚀 Deploy in 5 Steps

### Step 1 — Create GitHub repo

1. Go to https://github.com/new
2. Name it: `oracle-dba-ref`
3. Set to **Public** (required for free GitHub Pages)
4. **Do NOT** initialize with README (you already have files)
5. Click **Create repository**

---

### Step 2 — Push this project

In your terminal, inside this folder:

```bash
git init
git add .
git commit -m "Initial Oracle DBA reference site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/oracle-dba-ref.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

---

### Step 3 — Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source** → select **Deploy from a branch**
4. Branch: **gh-pages** / folder: **/ (root)**
5. Click **Save**

> ⚠️ The `gh-pages` branch is created automatically by the GitHub Action on first push. If it doesn't appear yet, wait ~2 minutes after your push.

---

### Step 4 — Update the site URL

Edit `mkdocs.yml` line 3:

```yaml
site_url: https://YOUR_USERNAME.github.io/oracle-dba-ref/
```

Then push again:
```bash
git add mkdocs.yml
git commit -m "Set site URL"
git push
```

---

### Step 5 — Watch it deploy

1. Go to your repo → **Actions** tab
2. You'll see the **Deploy Oracle DBA Reference** workflow running
3. After ~1-2 minutes → green ✅
4. Visit: `https://YOUR_USERNAME.github.io/oracle-dba-ref/`

---

## 🛠️ Local Preview (optional)

```bash
pip install -r requirements.txt
mkdocs serve
# → open http://127.0.0.1:8000
```

## ✏️ Add Content

All pages are Markdown files in `docs/`. Just edit, commit, and push — GitHub Actions rebuilds automatically.

```
docs/
├── index.md                      ← Home page
├── quick-reference.md            ← All commands one page
├── 01-architecture/              ← Section 1
├── 02-storage/                   ← Section 2
├── 03-users/                     ← Section 3
├── 04-security/                  ← Section 4
├── 05-auth/                      ← Section 5
└── 06-networking/                ← Section 6
```
