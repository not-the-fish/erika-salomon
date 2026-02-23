# Deploying to GCP (Firebase Hosting)

This site is built as a static export. To deploy to Firebase Hosting:

## Prerequisites

- Node.js and npm (for `npm run build`)
- [Firebase CLI](https://firebase.google.com/docs/cli) installed and logged in

## One-time setup

1. **Create a Firebase project** (if you don’t have one) in the [Firebase console](https://console.firebase.google.com/).

2. **Install Firebase CLI** (if needed):
   ```bash
   npm install -g firebase-tools
   firebase login
   ```

3. **Connect this folder to your Firebase project**:
   ```bash
   firebase use --add
   ```
   Select your project and choose an alias (e.g. `default`).

4. **Optional:** Create a `.firebaserc` file (or let the CLI create it) so the project ID is stored:
   ```json
   {
     "projects": {
       "default": "your-firebase-project-id"
     }
   }
   ```

## Deploy

1. Build the site:
   ```bash
   npm run build
   ```

2. Deploy to Firebase Hosting:
   ```bash
   firebase deploy
   ```

Your site will be live at `https://<project-id>.web.app` (and `https://<project-id>.firebaseapp.com`).

## Custom domain (erikasalomon.com)

1. In the [Firebase console](https://console.firebase.google.com/), open your project → **Hosting** → **Add custom domain**.
2. Enter `erikasalomon.com` (and optionally `www.erikasalomon.com`).
3. Follow the instructions to add the provided DNS records at your registrar (e.g. Bluehost). Typically you add A records and/or a CNAME as shown.
4. After DNS propagates, Firebase will provision SSL for your domain.

You can keep your domain registered at Bluehost and only point the DNS to Firebase; no need to move the whole domain.

## Git and not-the-fish repo

Initialize Git and point the remote to your not-the-fish repo using your SSH alias:

```bash
git init
git remote add origin git@<your-ssh-alias>:not-the-fish/erika-salomon.git
```

Replace `<your-ssh-alias>` with whatever host you use in `~/.ssh/config` for the not-the-fish GitHub account.
