# GitHub Pages Setup Guide

Follow these steps to upload your project to GitHub and enable GitHub Pages.

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon in the top right corner
3. Select **"New repository"**
4. Fill in the details:
   - **Repository name**: `Simulation` (or any name you prefer)
   - **Description**: "Federated Learning IoT Security Simulation"
   - **Visibility**: Choose Public (required for free GitHub Pages)
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click **"Create repository"**

## Step 2: Connect Your Local Repository to GitHub

After creating the repository, GitHub will show you commands. Use these commands in your terminal:

```bash
cd "C:\Users\kimow\Desktop\Simulation"
git remote add origin https://github.com/YOUR_USERNAME/Simulation.git
git branch -M main
git push -u origin main
```

**Replace `YOUR_USERNAME` with your actual GitHub username!**

## Step 3: Enable GitHub Pages

### Option A: Using GitHub Website (Recommended)

1. Go to your repository on GitHub
2. Click on **"Settings"** tab (at the top of the repository)
3. Scroll down to **"Pages"** in the left sidebar
4. Under **"Source"**, select:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
5. Click **"Save"**
6. Wait a few minutes for GitHub to build your site
7. Your site will be available at: `https://YOUR_USERNAME.github.io/Simulation/`

### Option B: Using GitHub Actions (Advanced)

If you want more control, you can use GitHub Actions, but the simple method above works great for static HTML files.

## Step 4: Update README with Your Live Link

After GitHub Pages is enabled, update the README.md file:
- Replace `YOUR_USERNAME` with your actual GitHub username in the "Live Demo" section

## Important Notes

- **File Naming**: GitHub Pages will automatically serve `index.html` if it exists. Since we have `main.html`, you have two options:
  1. **Keep main.html**: Access your site at `https://YOUR_USERNAME.github.io/Simulation/main.html`
  2. **Rename to index.html**: Rename `main.html` to `index.html` for automatic serving at the root URL

- **Build Time**: It may take 1-5 minutes for changes to appear on GitHub Pages after pushing

- **HTTPS**: GitHub Pages automatically provides HTTPS for your site

## Troubleshooting

### Site not loading?
- Check that the repository is **Public** (required for free GitHub Pages)
- Wait a few minutes after enabling Pages
- Check the "Pages" settings to see if there are any build errors

### Changes not showing?
- Make sure you've committed and pushed your changes:
  ```bash
  git add .
  git commit -m "Your commit message"
  git push
  ```
- Clear your browser cache or try incognito mode

## Next Steps

1. **Custom Domain** (Optional): You can add a custom domain in the Pages settings
2. **Update README**: Add screenshots, more documentation, or usage examples
3. **Add License**: Consider adding a LICENSE file if you want to specify usage terms

