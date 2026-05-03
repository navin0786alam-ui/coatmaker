# Netlify Deployment Guide for Static HTML/CSS/JS Website

A complete step-by-step guide to deploy your static website on Netlify.

---

## Table of Contents
1. [Project Folder Structure](#project-folder-structure)
2. [Prerequisites](#prerequisites)
3. [Deployment Steps](#deployment-steps)
4. [Configuration Files](#configuration-files)
5. [Post-Deployment](#post-deployment)
6. [Troubleshooting](#troubleshooting)

---

## Project Folder Structure

Organize your project like this:

```
coatmaker/
├── index.html
├── pages/
│   ├── about.html
│   ├── contact.html
│   └── products.html
├── css/
│   ├── style.css
│   ├── reset.css
│   └── responsive.css
├── js/
│   ├── main.js
│   ├── utils.js
│   └── api.js
├── images/
│   ├── logo.png
│   ├── hero.jpg
│   └── products/
│       ├── coat1.jpg
│       └── coat2.jpg
├── assets/
│   ├── fonts/
│   │   └── custom-font.woff2
│   └── icons/
│       └── menu-icon.svg
├── .gitignore
├── README.md
└── netlify.toml (optional)
```

### Folder Descriptions

| Folder | Purpose |
|--------|---------|
| **root** | Main HTML files (index.html, etc.) |
| **pages/** | Additional HTML pages |
| **css/** | Stylesheets for your website |
| **js/** | JavaScript files |
| **images/** | All images organized by purpose |
| **assets/** | Fonts, icons, and other resources |

---

## Prerequisites

- **GitHub Account** - Already have one ✓
- **Netlify Account** - Free tier available at [netlify.com](https://netlify.com)
- **Git installed** - Version control (optional but recommended)
- **Code editor** - VS Code, Sublime, etc.
- **Repository pushed to GitHub** - All files committed and pushed

---

## Deployment Steps

### Step 1: Prepare Your Repository

**1a. Create the folder structure locally:**

```bash
mkdir -p coatmaker/{css,js,images,assets/{fonts,icons},pages}
cd coatmaker
```

**1b. Create your index.html:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Coat Maker - Premium Coats</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header>
        <h1>Welcome to Coat Maker</h1>
        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="pages/about.html">About</a></li>
                <li><a href="pages/products.html">Products</a></li>
                <li><a href="pages/contact.html">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="hero">
            <h2>Premium Quality Coats</h2>
            <p>Discover our exclusive collection</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Coat Maker. All rights reserved.</p>
    </footer>

    <script src="js/main.js"></script>
</body>
</html>
```

**1c. Create your CSS file (css/style.css):**

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    color: #333;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 1rem 0;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

header h1 {
    text-align: center;
    margin-bottom: 1rem;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 2rem;
}

nav a {
    color: white;
    text-decoration: none;
    transition: color 0.3s;
}

nav a:hover {
    color: #3498db;
}

main {
    max-width: 1200px;
    margin: 2rem auto;
    padding: 0 1rem;
}

#hero {
    text-align: center;
    padding: 3rem 1rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border-radius: 8px;
}

#hero h2 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
}

footer {
    background-color: #2c3e50;
    color: white;
    text-align: center;
    padding: 1rem;
    margin-top: 3rem;
}

/* Responsive Design */
@media (max-width: 768px) {
    nav ul {
        flex-direction: column;
        gap: 1rem;
    }

    #hero h2 {
        font-size: 1.8rem;
    }
}
```

**1d. Create your JavaScript file (js/main.js):**

```javascript
// Main JavaScript file
document.addEventListener('DOMContentLoaded', function() {
    console.log('Coat Maker website loaded successfully!');

    // Example: Smooth scroll for navigation links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function (e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                target.scrollIntoView({
                    behavior: 'smooth'
                });
            }
        });
    });
});
```

**1e. Create .gitignore:**

```
# Environment variables
.env
.env.local

# IDE files
.vscode/
.idea/
*.swp
*.swo

# OS files
.DS_Store
Thumbs.db

# Dependencies (if using npm in future)
node_modules/
package-lock.json

# Netlify
.netlify/
```

**1f. Initialize git and push to GitHub:**

```bash
git init
git add .
git commit -m "Initial commit: static website structure"
git branch -M main
git remote add origin https://github.com/navin0786alam-ui/coatmaker.git
git push -u origin main
```

---

### Step 2: Sign Up for Netlify

1. Go to [netlify.com](https://netlify.com)
2. Click **Sign Up**
3. Choose **Sign up with GitHub** (recommended)
4. Authorize Netlify to access your GitHub account
5. Complete your profile setup

---

### Step 3: Deploy via GitHub

**Option A: Automatic Deployment (Recommended)**

1. Log in to Netlify Dashboard
2. Click **Add new site** → **Import an existing project**
3. Choose **GitHub** as your git provider
4. Search for and select `coatmaker` repository
5. Configure build settings:
   - **Branch to deploy**: `main`
   - **Build command**: Leave empty (for static sites)
   - **Publish directory**: `.` (root, or `public` if you have one)
6. Click **Deploy site**

Netlify will:
- Create a unique subdomain for your site
- Deploy your files
- Set up automatic deployments on every `main` branch push

**Option B: Manual Deployment**

1. In Netlify Dashboard, click **Add new site** → **Deploy manually**
2. Drag and drop your project folder onto the interface
3. Wait for deployment to complete

---

### Step 4: Configure Your Site (Optional)

**Update Site Name:**

1. Go to **Site settings** → **General**
2. Click **Change site name**
3. Enter your desired subdomain (e.g., `coatmaker`)
4. Your site will be: `https://coatmaker.netlify.app`

**Add Custom Domain (Optional):**

1. Go to **Domain settings**
2. Click **Add custom domain**
3. Enter your domain name
4. Follow DNS configuration instructions

---

## Configuration Files

### netlify.toml (Optional)

Create a `netlify.toml` file in your project root for advanced configuration:

```toml
[build]
  command = ""
  publish = "."

[build.environment]
  # Set environment variables
  NODE_ENV = "production"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "SAMEORIGIN"
    X-Content-Type-Options = "nosniff"
    X-XSS-Protection = "1; mode=block"

# Cache headers for assets
[[headers]]
  for = "/css/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/js/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/images/*"
  [headers.values]
    Cache-Control = "public, max-age=604800"
```

---

## Post-Deployment

### Step 5: Verify Your Deployment

1. Visit your Netlify URL (e.g., `https://coatmaker.netlify.app`)
2. Check all pages load correctly
3. Test links and navigation
4. Verify images and styling display properly
5. Test on mobile devices

### Step 6: Enable Continuous Deployment

Every time you push to the `main` branch:

```bash
git add .
git commit -m "Update: new feature"
git push origin main
```

Netlify automatically deploys your changes (usually within 1-2 minutes).

### Step 7: Set Up Notifications (Optional)

1. **Slack Integration**: Go to **Site settings** → **Build & deploy** → **Notifications**
2. **Email Notifications**: Get updates on deployment status

---

## Troubleshooting

### Issue: Site shows blank page

**Solution:**
- Ensure `index.html` is in the root directory
- Check build logs: **Deploys** → Click latest deploy → **Deploy log**
- Verify file paths are correct (case-sensitive on Linux/Mac)

### Issue: CSS/JS files not loading

**Solution:**
- Use relative paths: `href="css/style.css"` not `href="/css/style.css"`
- Check file names match exactly (case-sensitive)
- Clear browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)

### Issue: Images not displaying

**Solution:**
- Verify image paths are relative: `src="images/logo.png"`
- Ensure images are committed to git (not in `.gitignore`)
- Check file formats are supported (JPG, PNG, SVG, WebP)

### Issue: 404 errors on page refresh

**Solution:**
- Add the redirect rule in `netlify.toml` (shown above)
- This routes all requests to `index.html` for client-side routing

### Issue: Build fails

**Solution:**
- Check **Deploy log** for specific errors
- Ensure all file paths are correct
- Verify no syntax errors in HTML/CSS/JS
- Try clearing cache: **Site settings** → **Build & deploy** → **Clear cache & retry**

---

## Performance Optimization Tips

1. **Minify CSS/JS**: Use online tools or build tools
2. **Optimize Images**: Compress before uploading
3. **Use WebP format**: Modern image format with better compression
4. **Lazy load images**: Load images only when needed
5. **Enable GZIP compression**: Netlify does this automatically
6. **Minimize HTTP requests**: Combine files where possible

---

## Security Best Practices

1. **Enable HTTPS**: Netlify provides free SSL certificates
2. **Set security headers**: Use the `netlify.toml` example above
3. **Validate user input**: If collecting form data
4. **Keep dependencies updated**: If using npm packages
5. **Use environment variables**: For sensitive data (API keys, etc.)

---

## Next Steps

After successful deployment:

1. ✅ Test your live site thoroughly
2. ✅ Set up a custom domain
3. ✅ Configure analytics (Google Analytics, Plausible)
4. ✅ Add a form handler (Netlify Forms, Formspree)
5. ✅ Optimize for SEO
6. ✅ Set up monitoring and alerts

---

## Useful Resources

- [Netlify Documentation](https://docs.netlify.com/)
- [Netlify CLI Guide](https://docs.netlify.com/cli/get-started/)
- [HTML Best Practices](https://developer.mozilla.org/en-US/docs/Learn/HTML)
- [CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

---

**Last Updated**: 2026-05-03
**For Questions**: Check Netlify Support or GitHub Issues
