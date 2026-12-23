# Mahadevan B – Portfolio

🔥 **Live site:** https://portfolio-mahadevan-b.web.app/

Personal portfolio built with **Vite + React + TypeScript + Tailwind / shadcn-ui**, hosted on **Firebase Hosting**.

---

## How this project works (read this first)

| What | Where |
|------|-------|
| Source code | GitHub – `https://github.com/b-mahadevan/portfolio-mahadevan-b` |
| Live website | Firebase Hosting – project id `portfolio-mahadevan-b` |
| Page content (about, experience, projects, certificates, contact) | `src/pages/Index.tsx` |
| Images + resume PDF | `public/assets/` (**not in git**, see below) |

- **GitHub does NOT deploy the site.** Pushing to GitHub only saves the code.
- The site is deployed **manually from the local machine** with the Firebase CLI
  (`npm run build` → `firebase deploy`). There is no CI/GitHub Action.
- `public/assets/` is listed in `.gitignore`, so the **resume PDF and all images
  exist only on the local machine (and on Firebase)**. If you clone the repo on a
  new computer, that folder will be missing – keep a backup of it (Google Drive etc.).

### Files expected in `public/assets/`

```
Mahadevan B.pdf        ← resume (the "View Resume" button links here)
photo.jpg              ← profile photo
airplane-sunset.jpg    ← British Airways project image
ipl.avif               ← IPL project image
rubbish.avif           ← waste classification project image
visualization.avif     ← visualization project image
github.png
linkedin.png
```

---

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS) and npm
- Firebase CLI (only needed to deploy):
  ```sh
  npm install -g firebase-tools
  firebase login          # log in with the Google account that owns the Firebase project
  ```

---

## Run locally

```sh
# 1. Clone
git clone https://github.com/b-mahadevan/portfolio-mahadevan-b.git
cd portfolio-mahadevan-b

# 2. Restore the assets folder (copy your backup into public/assets/)

# 3. Install dependencies
npm install

# 4. Start the dev server (hot reload)
npm run dev
```

Open http://localhost:8080

Other scripts:

| Command | What it does |
|---------|--------------|
| `npm run dev` | Dev server on port 8080 |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the built `dist/` locally to check before deploying |
| `npm run lint` | Run ESLint |

---

## Deploy to Firebase

```sh
npm run build        # creates dist/ (includes public/assets)
firebase deploy      # uploads dist/ to Firebase Hosting
```

Firebase config is already in the repo:
- `.firebaserc` → default project `portfolio-mahadevan-b`
- `firebase.json` → serves `dist/`, rewrites all routes to `index.html` (SPA)

After deploy, check https://portfolio-mahadevan-b.web.app/ (hard refresh with
`Ctrl + F5` if you still see the old version).

---

## Common tasks

### Update the resume
1. Replace `public/assets/Mahadevan B.pdf` with the new file (**keep the same name**).
2. `npm run build`
3. `firebase deploy`

Nothing to commit – the PDF is git-ignored. (Back up the new PDF.)

### Update text / experience / projects / certificates
1. Edit `src/pages/Index.tsx`
2. Check it with `npm run dev`
3. Commit and push to GitHub:
   ```sh
   git add .
   git commit -m "Describe the change"
   git push
   ```
4. Deploy: `npm run build` then `firebase deploy`

> Remember: `git push` and `firebase deploy` are **separate** steps. Pushing does
> not update the live site, and deploying does not save code to GitHub.

---

## Troubleshooting

### `firebase deploy` fails with "Assertion failed: resolving hosting target of a site with no site name…"
This message is misleading – the real cause is an **expired Firebase login**
(check `firebase-debug.log`: you'll see `401 UNAUTHENTICATED` / token refresh `400`).
This happens when you haven't deployed for a few months. Fix:

```sh
firebase login --reauth     # sign in with the Google account that owns the project
firebase projects:list      # portfolio-mahadevan-b should be listed
npm run build
firebase deploy
```
