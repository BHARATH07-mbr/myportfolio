# Host Webpage on GitHub Pages

## Steps to Deploy

```bash
# Step 1: Initialize git
git init

# Step 2: Add files
git add .

# Step 3: Commit
git commit -m "Initial commit"

# Step 4: Create repo on GitHub, then push
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

## Enable GitHub Pages
1. Go to your GitHub repo
2. Click **Settings** → **Pages**
3. Under Source, select **main** branch → **/ (root)**
4. Click **Save**
5. Your site is live at: `https://YOUR_USERNAME.github.io/YOUR_REPO/`
