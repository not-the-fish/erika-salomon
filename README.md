# Erika Salomon — Personal site

Static site for [erikasalomon.com](https://erikasalomon.com): consulting and contact. Built with [Astro](https://astro.build), deployed to Firebase Hosting (GCP).

## Commands

| Command           | Action                              |
| ----------------- | ----------------------------------- |
| `npm install`     | Install dependencies                |
| `npm run dev`     | Start dev server at `localhost:4321` |
| `npm run build`   | Build production site to `./dist/`  |
| `npm run preview` | Preview the build locally           |

## Project structure

- **`src/pages/`** — Routes: Home, Services, About, Contact
- **`src/layouts/Layout.astro`** — Shared header, footer, and styles
- **`src/styles/global.css`** — Global typography and layout

## Deploy

See **[DEPLOYMENT.md](DEPLOYMENT.md)** for Firebase Hosting setup and custom domain (erikasalomon.com).

## Git remote

Use the not-the-fish GitHub account and your SSH alias:

```bash
git remote add origin git@<your-ssh-alias>:not-the-fish/erika-salomon.git
```

Replace `<your-ssh-alias>` with the host from your `~/.ssh/config`.
