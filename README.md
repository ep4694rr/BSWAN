# BSWAN HOME Capital Planning - Free Demo Deployment Guide

## 📦 Package Contents

- `demo.html` - Landing page with feature overview
- `index.html` - Main application (BSWAN HOME Capital Planning)
- `README.md` - This file

## 🚀 Quick Deployment Options

### Option 1: GitHub Pages (FREE & EASIEST)

1. **Create a GitHub account** (if you don't have one)
   - Go to https://github.com
   - Sign up for free

2. **Create a new repository**
   - Click "New repository"
   - Name it: `bswan-demo` (or any name)
   - Make it PUBLIC
   - Don't add README, .gitignore, or license
   - Click "Create repository"

3. **Upload files**
   - Click "uploading an existing file"
   - Drag and drop both `demo.html` and `index.html`
   - Commit the files

4. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Source: Deploy from a branch
   - Branch: main → / (root)
   - Save

5. **Access your demo**
   - URL: `https://YOUR-USERNAME.github.io/bswan-demo/demo.html`
   - Share this link with users!

**Time to deploy: ~5 minutes**

---

### Option 2: Netlify Drop (FREE)

1. Go to https://app.netlify.com/drop
2. Drag the entire folder containing both files
3. Get instant URL like: `https://random-name-123.netlify.app/demo.html`
4. (Optional) Claim the site and customize the URL

**Time to deploy: ~1 minute**

---

### Option 3: Vercel (FREE)

1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "Add New" → "Project"
4. Import your GitHub repository
5. Deploy!
6. URL: `https://bswan-demo.vercel.app/demo.html`

**Time to deploy: ~3 minutes**

---

### Option 4: Your Own Web Server

Simply upload both files to any web server that serves HTML files:
- Apache
- Nginx
- Any shared hosting (Bluehost, SiteGround, etc.)

Place files in public_html or www directory.

---

## 🔗 Sharing the Demo

### Landing Page URL
`https://your-domain.com/demo.html`

### Direct App URL
`https://your-domain.com/index.html`

---

## 📱 User Instructions

Once deployed, users can:

1. **Visit the demo.html landing page**
   - See feature overview
   - Click "Launch Demo Application"

2. **Use the application**
   - Pre-loaded with Indiana Portfolio data
   - Edit properties and scope items
   - Adjust budget allocations
   - Export professional PDFs
   - All data saved in browser

3. **Reset data** (if needed)
   - Open browser console (F12)
   - Type: `localStorage.clear()` and press Enter
   - Refresh page

---

## 💾 Data Storage

- **100% client-side** - No server/database needed
- **localStorage** - Data persists in user's browser
- **Private** - Data never leaves the user's computer
- **Per-browser** - Each browser has separate data

---

## 🎨 Customization

### Change Branding
Edit `index.html` and search for:
- `BSWAN HOME` - Company name
- `Property Management & Capital Improvements` - Tagline
- `Indiana Portfolio Division` - Division name

### Change Colors
Edit the CSS variables in `index.html`:
```css
--primary: #2563eb;
--primary-dark: #1e40af;
```

### Change Demo Data
Edit the default data in `index.html` around line ~5500
Or users can manually enter their own data via the UI.

---

## 🌐 Recommended Hosting

**Best for Free Demo:**
1. **GitHub Pages** - Most reliable, custom domain support
2. **Netlify** - Fastest deployment, great CDN
3. **Vercel** - Modern, automatic HTTPS

All options:
- ✅ Free forever
- ✅ HTTPS enabled
- ✅ No credit card required
- ✅ Global CDN
- ✅ Custom domain support (optional)

---

## 📊 Analytics (Optional)

Add Google Analytics to track usage:

1. Get GA tracking code
2. Add to `<head>` of both HTML files:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA-XXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA-XXXXXX');
</script>
```

---

## 🔒 Security Notes

- No sensitive data should be entered in demo version
- All data stored locally in user's browser
- No data transmitted to any server
- Users should not enter real financial data
- Add disclaimer on demo page if needed

---

## 📞 Support

For deployment help:
- GitHub Pages: https://docs.github.com/pages
- Netlify: https://docs.netlify.com
- Vercel: https://vercel.com/docs

---

## 🎉 You're Ready!

Choose your preferred hosting option above and deploy in minutes.
Share the demo.html URL with users to let them try the application.

**Example URLs:**
- Landing Page: `https://your-site.com/demo.html`
- Direct App: `https://your-site.com/index.html`

Good luck with your demo! 🚀
