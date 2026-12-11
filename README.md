# Aladdin365 Email Signature Generator

A static web page where every Aladdin365 employee enters their name, designation, mobile number and work email, sees a live preview, and copies a Gmail/Outlook-ready HTML signature.

No build step and no dependencies: it is plain HTML, CSS and JavaScript.

## Project structure

```
aladdin365-signature/
├── index.html          Generator page (form, live preview, copy buttons, signature template)
├── assets/
│   ├── logo.png        Aladdin365 logo (2x, shown at 188 x 59)
│   ├── facebook.png    Social icons (2x, shown at 20 x 20)
│   ├── instagram.png
│   └── linkedin.png
├── vercel.json         Caching and CORS headers for /assets
├── .gitignore
└── README.md
```

## 1. Put it on GitHub

**Website (no command line):**
1. Go to https://github.com/new, name the repo `aladdin365-signature`, click **Create repository**.
2. Click **uploading an existing file**, drag in everything from this folder (including the `assets` folder), and click **Commit changes**.

**Command line:**
```bash
cd aladdin365-signature
git init
git add .
git commit -m "Aladdin365 email signature generator"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/aladdin365-signature.git
git push -u origin main
```

## 2. Deploy on Vercel

1. Go to https://vercel.com/new and sign in with GitHub.
2. **Import** the `aladdin365-signature` repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Click **Deploy**. You get a URL like `https://aladdin365-signature.vercel.app`.
5. Optional: Project → Settings → Domains → add `signature.aladdin365.com`.

Every push to `main` redeploys automatically.

## 3. Share with employees

Send them the Vercel URL. They fill in their details, click **Copy signature**, and paste it into Gmail or Outlook. Instructions are on the page.

## How images work

`IMAGE_BASE_URL` in `index.html` is empty by default, so the copied signature loads images from the `assets` folder of the site the page is hosted on, for example
`https://aladdin365-signature.vercel.app/assets/logo.png`.

- Keep the Vercel project live and don't rename or remove `assets/`, or sent emails will show broken images.
- If you add a custom domain, open the page from that domain before copying, so signatures use the permanent address.
- To host images somewhere else, set `IMAGE_BASE_URL` to that HTTPS folder (ending in `/`).
- Copying is blocked when the page is opened as a local file, because emails need HTTPS image links.

## Editing

- **Links and website:** the `CONFIG` block at the top of the `<script>` in `index.html`.
- **Colours:** the `COLORS` object right below it.
- **Layout:** the `buildSignature()` function (email-safe tables and inline CSS).
- **Images:** replace files in `assets/` with the same names. For best quality, export from Illustrator as RGB PNG at 2x.

## Email-client notes

- Nested tables and inline CSS only, so it works in Gmail, Outlook (web, new and classic) and Apple Mail.
- Poppins is used where installed; otherwise Segoe UI or Helvetica/Arial.
- Signature size: 640 x 160 px.
