# Sadhana Kumari — Talent Acquisition Portfolio

A professional portfolio website for Sadhana Kumari, Talent Acquisition Specialist & IT Recruiter.

## Quick Start

Just open `index.html` in a browser — no build step needed.

## Deploy to GitHub Pages (Recommended)

1. **Push to GitHub:**
   ```bash
   cd portfolio
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Click **Save**

3. Your site will be live at: `https://YOUR_USERNAME.github.io/portfolio/`

## Alternative: Deploy to Netlify

1. Go to [netlify.com](https://www.netlify.com/) → **Add new site** → **Import an existing project**
2. Connect your GitHub repo
3. Build command: *(leave blank)*, Publish directory: `.`
4. Click **Deploy** — site goes live instantly with a free `.netlify.app` URL

## Alternative: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com/) → **New Project** → Import your GitHub repo
2. Framework: **Other**, Output Directory: `.`
3. Click **Deploy**

## Contact Form

The contact form currently uses a `mailto:` fallback. To enable proper form submissions:
1. Sign up at [formspree.io](https://formspree.io/)
2. Create a form and copy your form endpoint ID
3. In `index.html`, replace `your-form-id` in the form action URL with your actual ID

## Tech Stack

- HTML5 + CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (scroll animations, mobile menu)
- Google Fonts (Inter + Playfair Display)
- Font Awesome 6 icons
- Fully responsive (mobile-first)
