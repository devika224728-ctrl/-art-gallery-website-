# GitHub Deployment Guide

This guide will help you deploy your Art Gallery website to GitHub Pages for free hosting.

## 🚀 Quick Deployment Steps

### 1. Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., `art-gallery-website`)
5. Make it **Public** (required for free GitHub Pages)
6. Don't initialize with README (we already have files)
7. Click "Create repository"

### 2. Upload Your Files

#### Option A: Using GitHub Web Interface
1. In your new repository, click "uploading an existing file"
2. Drag and drop all your project files:
   - `index.html`
   - `login.html`
   - `signup.html`
   - `gallery.html`
   - `art-display.html`
   - `art1.html`
   - `art2.html`
   - `art3.html`
   - `art4.html`
   - `art5.html`
   - `styles.css`
   - `README.md`
3. Add commit message: "Initial commit - Art Gallery Website"
4. Click "Commit changes"

#### Option B: Using Git Command Line
```bash
# Navigate to your project folder
cd /path/to/your/art-gallery-project

# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit - Art Gallery Website"

# Add remote repository (replace with your GitHub username and repo name)
git remote add origin https://github.com/YOUR_USERNAME/art-gallery-website.git

# Push to GitHub
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down to "Pages" section in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Choose "main" branch
6. Select "/ (root)" folder
7. Click "Save"

### 4. Access Your Website

1. GitHub will provide you with a URL like: `https://YOUR_USERNAME.github.io/art-gallery-website`
2. It may take 5-10 minutes for the site to be available
3. You can find the URL in the "Pages" section of your repository settings

## 🔧 Custom Domain (Optional)

If you want to use a custom domain:

1. In your repository settings, go to "Pages"
2. Enter your custom domain in the "Custom domain" field
3. Add a `CNAME` file to your repository root with your domain name
4. Configure DNS settings with your domain provider

## 📝 Important Notes

- **Repository must be public** for free GitHub Pages hosting
- **Main file must be named `index.html`** (which we have)
- **All file paths are case-sensitive**
- **Changes may take a few minutes to appear**

## 🐛 Troubleshooting

### Site Not Loading
- Check that your repository is public
- Verify that GitHub Pages is enabled in settings
- Wait 5-10 minutes for initial deployment

### Images Not Showing
- Ensure all image URLs in your HTML are accessible
- Check that external image links are working

### Styling Issues
- Verify that `styles.css` is properly linked
- Check that Bootstrap CDN links are working

## 🔄 Updating Your Site

To update your website:

1. Make changes to your local files
2. Commit and push changes to GitHub:
   ```bash
   git add .
   git commit -m "Update website content"
   git push origin main
   ```
3. Changes will automatically deploy to your live site

## 📊 Analytics (Optional)

To track your website visitors:

1. Go to repository settings
2. Scroll to "Pages" section
3. Check "Enforce HTTPS" for security
4. Consider adding Google Analytics to your HTML files

## 🎯 Final Checklist

- [ ] Repository is public
- [ ] All files uploaded to GitHub
- [ ] GitHub Pages enabled
- [ ] Website URL working
- [ ] All pages accessible
- [ ] Responsive design working on mobile
- [ ] All links and navigation working

## 📞 Support

If you encounter issues:

1. Check GitHub Pages documentation
2. Verify all file names and paths
3. Ensure repository is public
4. Wait for deployment to complete

Your Art Gallery website should now be live and accessible to the world! 🌟
