# GitHub Setup

Quick guide to publish your repository.

## 1. Create Repository

1. Go to [github.com/new](https://github.com/new)
2. **Name:** `context-engineering`
3. **Description:** "The Post-Prompt Era: Context Engineering in AI"
4. **Public** ✓
5. Don't initialize with README
6. Click "Create repository"

## 2. Push Code

```bash
cd /Users/Sour/context-engineering

# Add remote
git remote add origin https://github.com/khaosans/context-engineering.git

# Push
git push -u origin main
```

**Using SSH?**
```bash
git remote add origin git@github.com:khaosans/context-engineering.git
git push -u origin main
```

## 3. Enable GitHub Pages

1. Repository → **Settings** → **Pages**
2. **Source:** Branch `main`, folder `/ (root)`
3. **Save**

Live at: `https://khaosans.github.io/context-engineering/post-prompt-era.html`

*(Takes 2-5 minutes to deploy)*

## 4. Add Topics (Optional)

Repository → About (⚙️ icon) → Topics:
- `ai`
- `context-engineering`
- `llm`
- `rag`
- `machine-learning`

## Quick Commands

```bash
# Check status
git status

# View remote
git remote -v

# Future updates
git add .
git commit -m "Update message"
git push
```

## Troubleshooting

**Authentication error?**
```bash
# Use GitHub CLI
brew install gh
gh auth login
git push -u origin main
```

**Remote exists?**
```bash
git remote remove origin
git remote add origin https://github.com/khaosans/context-engineering.git
```

---

**Done!** Share: `https://khaosans.github.io/context-engineering/post-prompt-era.html`

