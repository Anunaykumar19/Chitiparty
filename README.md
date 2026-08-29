# Chiti Janta Party

Static parody site. No build step, no dependencies.

```
index.html    the whole site (HTML + CSS + JS)
logo.png      party logo
vercel.json   cache and security headers
```

## Local preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy to Vercel

Option 1, from this folder:

```bash
npx vercel --prod
```

Option 2, push to GitHub and import the repo at vercel.com. Framework preset: **Other**. Leave build command and output directory empty.

## After deploy

Update the Open Graph image URL in `index.html` if you want the WhatsApp and X previews to point at an absolute URL:

```html
<meta property="og:image" content="https://your-domain.vercel.app/logo.png">
```

Relative works on most platforms, absolute is safer.
