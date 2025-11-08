# Deploying Blog Editor to ozumaki.online

This guide will help you deploy your Astro blog editor to **ozumaki.online** using Cloudflare Pages.

## Prerequisites

- GitHub account
- Cloudflare account with ozumaki.online domain
- Git installed

## Step 1: Push to GitHub

### Add all files and commit:

```bash
git add .
git commit -m "Initial commit: Astro blog editor for ozumaki.online"
```

### Create GitHub repository and push:

1. Go to https://github.com/new
2. Create a repository named `blog-editor-astro`
3. Push your code:

```bash
git remote add origin https://github.com/YOUR_USERNAME/blog-editor-astro.git
git branch -M main
git push -u origin main
```

## Step 2: Deploy to Cloudflare Pages

### Connect GitHub to Cloudflare:

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Click **Workers & Pages**
3. Click **Create application** → **Pages** → **Connect to Git**
4. Select your `blog-editor-astro` repository
5. Click **Begin setup**

### Configure Build Settings:

- **Project name**: `blog-editor-astro`
- **Production branch**: `main`
- **Framework preset**: `Astro`
- **Build command**: `npm run build`
- **Build output directory**: `dist`

### Environment Variables (if needed):

- `NODE_VERSION`: `18` or `20`

### Deploy:

Click **Save and Deploy** and wait 2-3 minutes for the build.

## Step 3: Connect Custom Domain

### Add ozumaki.online to your Cloudflare Pages project:

1. In your Pages project, go to **Custom domains**
2. Click **Set up a custom domain**
3. Enter: `ozumaki.online`
4. Click **Continue**

### DNS Configuration:

Cloudflare will automatically configure DNS if your domain is on Cloudflare:

- It will create a CNAME record pointing to your Pages project
- SSL certificate will be automatically provisioned

**Your site will be live at**: https://ozumaki.online

## Step 4: Subdomain (Optional)

To use a subdomain like `blog.ozumaki.online`:

1. Add custom domain: `blog.ozumaki.online`
2. Cloudflare will create the CNAME record automatically

## Continuous Deployment

Every time you push to GitHub:

```bash
git add .
git commit -m "Update blog editor"
git push
```

Cloudflare Pages will automatically:
- Build your project
- Deploy the new version
- Update your live site

## Build Commands Reference

```bash
# Development
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Troubleshooting

### Build Fails

1. Check build logs in Cloudflare Pages dashboard
2. Ensure all dependencies are in `package.json`
3. Verify Node version compatibility

### Domain Not Working

1. Check DNS settings in Cloudflare
2. Verify CNAME record points to Pages project
3. Wait for DNS propagation (up to 24 hours, usually faster)
4. Ensure SSL certificate is active

### API Routes

If using API routes, they'll work automatically with Cloudflare's edge runtime.

## Project Structure

```
eminent-ellipse/
├── src/
│   ├── components/
│   │   └── BlogEditor.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs (configured for Cloudflare + ozumaki.online)
└── package.json
```

## Next Steps

1. ✅ Push to GitHub
2. ✅ Connect to Cloudflare Pages
3. ✅ Configure custom domain (ozumaki.online)
4. ✅ Deploy and test

---

**Your blog editor will be live at**: https://ozumaki.online 🚀

For support: https://developers.cloudflare.com/pages/
