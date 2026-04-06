# Joey — Property Management Consulting Website

A premium static HTML/CSS consulting site. No build step, no dependencies, no npm. Just open `index.html` and it works.

---

## 📁 File Structure

```
pm-consulting/
├── index.html      ← Single-page site (all sections)
├── style.css       ← All styles
└── README.md       ← This file
```

---

## 🚀 Deployment Options

### Option 1: Netlify (Recommended — Free, Fast, Easy)

1. Go to [netlify.com](https://netlify.com) and create a free account.
2. From your dashboard, click **"Add new site" → "Deploy manually"**.
3. Drag and drop the entire `pm-consulting/` folder onto the upload area.
4. Your site is live in seconds at a Netlify subdomain (e.g. `joey-consulting.netlify.app`).
5. To use a custom domain: **Site settings → Domain management → Add custom domain**.

**Pro tip:** For continuous deployment, push this folder to a GitHub repo and connect it to Netlify — every git push auto-deploys.

---

### Option 2: GitHub Pages (Free)

1. Create a new GitHub repository (e.g. `pm-consulting`).
2. Upload `index.html` and `style.css` to the repo root.
3. Go to **Settings → Pages → Source → Deploy from branch → `main` → `/ (root)`**.
4. Your site goes live at `https://yourusername.github.io/pm-consulting/`.

---

### Option 3: Vercel (Free, Fast)

1. Go to [vercel.com](https://vercel.com) and sign up.
2. Click **"New Project" → "Import Git Repository"** (or deploy from the Vercel CLI).
3. Select your repo, leave all settings default, click **Deploy**.

---

### Option 4: Any Web Host (FTP)

1. Upload `index.html` and `style.css` to your hosting root (e.g. `public_html/`).
2. Done.

---

## ✉️ Setting Up the Contact Form

The form is pre-wired for **Formspree** (free tier: 50 submissions/month).

1. Go to [formspree.io](https://formspree.io) and create a free account.
2. Create a new form — you'll get an endpoint like `https://formspree.io/f/abcdefgh`.
3. In `index.html`, find this line and replace the action URL:

```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**Alternative — mailto link:**
Replace the `action` attribute with `action="mailto:youremail@example.com"` and add `enctype="text/plain"`. Note: this opens the user's email client and is less reliable.

---

## ✏️ Customization Checklist

Before going live, update these placeholders in `index.html`:

| What | Where to Find It |
|------|-----------------|
| Contact form endpoint | `<form action="...">` in the `#contact` section |
| Your photo | `about-image-placeholder` div — replace with `<img>` tag |
| Your story | `[YOUR STORY HERE]` block in the `#about` section |
| Years of experience, properties improved, team members trained | `.about-credentials` section |
| Footer year & name | Bottom of `<footer>` |
| Your email (optional) | Anywhere you want direct contact info |

---

## 🎨 Design Tokens (easy to change)

All colors and fonts are defined as CSS variables at the top of `style.css`:

```css
:root {
  --navy:   #0A0F1E;   /* Background */
  --gold:   #C9A84C;   /* Accent color */
  --white:  #FFFFFF;   /* Headings */
  --muted:  #8A96AC;   /* Body text */
}
```

---

## 📱 Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Fully mobile responsive. No polyfills needed.

---

## 📜 License

This site is built for Joey's personal consulting business. All rights reserved.
