# GitHub Pages Deployment Guide

## Step-by-Step Instructions for Hosting Your Website

### Prerequisites
- GitHub account
- Git installed on your computer
- Basic command line knowledge

---

## Method 1: Using Git Command Line

### 1. Create a New Repository on GitHub

1. Go to [GitHub](https://github.com)
2. Click the **+** icon → **New repository**
3. Name it (e.g., `digital-marketing-agency`)
4. Make it **Public** (required for free GitHub Pages)
5. **Do NOT** initialize with README (we already have one)
6. Click **Create repository**

### 2. Push Your Code

Open terminal/command prompt in your project folder:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit your files
git commit -m "Initial commit: Digital marketing agency website"

# Rename branch to main
git branch -M main

# Add remote repository (replace with your username and repo name)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Click **Pages** (left sidebar)
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

### 4. Access Your Website

- Wait 1-2 minutes for deployment
- Your site will be live at:
  ```
  https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
  ```

---

## Method 2: Using GitHub Desktop (Easier for Beginners)

### 1. Download GitHub Desktop
- Download from [desktop.github.com](https://desktop.github.com)
- Install and sign in with your GitHub account

### 2. Create Repository
1. Click **File** → **New Repository**
2. Name: `digital-marketing-agency`
3. Local path: Choose where to save
4. Click **Create Repository**

### 3. Add Your Files
1. Copy all your website files into the repository folder
2. GitHub Desktop will show the changes
3. Add a commit message (e.g., "Initial website files")
4. Click **Commit to main**

### 4. Publish to GitHub
1. Click **Publish repository**
2. Uncheck "Keep this code private"
3. Click **Publish repository**

### 5. Enable GitHub Pages
- Follow Step 3 from Method 1 above

---

## Method 3: Direct Upload (Quick & Easy)

### 1. Create Repository
- Create new repository on GitHub as described in Method 1

### 2. Upload Files
1. In your repository, click **Add file** → **Upload files**
2. Drag and drop all your files (index.html, css, js folders)
3. Add commit message
4. Click **Commit changes**

### 3. Enable GitHub Pages
- Follow Step 3 from Method 1 above

---

## Updating Your Website

### Using Git Command Line:
```bash
# Make your changes to files
# Then:

git add .
git commit -m "Description of changes"
git push
```

### Using GitHub Desktop:
1. Make changes to your files
2. Review changes in GitHub Desktop
3. Add commit message
4. Click **Commit to main**
5. Click **Push origin**

### Direct Upload:
1. Go to repository on GitHub
2. Navigate to file you want to edit
3. Click pencil icon (Edit)
4. Make changes
5. Commit changes

---

## Custom Domain (Optional)

If you want to use your own domain (e.g., www.youragency.com):

1. Buy a domain from a registrar (GoDaddy, Namecheap, etc.)
2. In GitHub repo → Settings → Pages → Custom domain
3. Enter your domain
4. In your domain registrar, add these DNS records:
   ```
   A Record: 185.199.108.153
   A Record: 185.199.109.153
   A Record: 185.199.110.153
   A Record: 185.199.111.153
   CNAME: YOUR_USERNAME.github.io
   ```

---

## Troubleshooting

### Site not loading?
- Wait 5-10 minutes after enabling Pages
- Check that repository is Public
- Verify `index.html` is in root folder
- Clear browser cache

### Changes not showing?
- Wait a few minutes for deployment
- Force refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- Check if commit was successful

### 404 Error?
- Ensure `index.html` exists in root
- Check URL is correct: `username.github.io/repo-name/`
- Repository must be Public

### CSS/JS not loading?
- Check file paths in `index.html`
- Paths should be relative: `css/styles.css` not `/css/styles.css`

---

## Best Practices

1. **Test Locally First**
   - Always test changes locally before pushing
   - Use local server to preview

2. **Meaningful Commit Messages**
   ```bash
   git commit -m "Add contact form validation"  # Good
   git commit -m "Update"                        # Bad
   ```

3. **Regular Updates**
   - Commit small changes frequently
   - Don't wait to commit everything at once

4. **Backup**
   - GitHub is your backup
   - Keep local copy safe too

---

## Additional Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Desktop Guide](https://docs.github.com/en/desktop)
- [Git Basics Tutorial](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [Markdown Guide](https://www.markdownguide.org/) (for README files)

---

## Quick Reference

```bash
# Clone repository
git clone https://github.com/username/repo-name.git

# Check status
git status

# Add files
git add .                    # Add all files
git add filename.html        # Add specific file

# Commit changes
git commit -m "Your message"

# Push to GitHub
git push

# Pull latest changes
git pull

# Create new branch
git checkout -b branch-name

# Switch branches
git checkout main
```

---

**Good luck with your school project! 🚀**
