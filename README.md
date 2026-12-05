# TextPigeon

**Live site: [textpigeon.ca](https://textpigeon.ca)**

TextPigeon is a real-time chat app. You sign up, add friends, and talk with them in group channels or direct messages.

It started as an internal messaging tool for a **dental clinic**, so staff could message each other without leaving the browser. It's now **open to the public**: anyone can create an account and start chatting.

The live site is **self-hosted on a Raspberry Pi 5**, running in a small Kubernetes cluster (minikube).

## Features

- **Accounts:** sign up with email verification (a 6-digit code sent by email). Log in with your username or email.
- **Friends:** send, accept and deny friend requests, and unfriend people.
- **Channels:** create group channels and invite friends to them.
- **Direct messages:** one-on-one conversations with friends.
- **Channel admins:** grant or remove admin rights for channel members.
- **Search:** find friends and channels quickly.
- **Rich messages:** attachments, links, reactions and threads, provided by Stream.

## Screenshots

<!--
  Save screenshots in docs/screenshots/ using the exact file names below (PNG).
  Tip: hide personal info (real emails, verification codes, friends' names) before saving.
-->

### Email verification
New users enter the 6-digit code sent to their email to finish signing up.

<!-- Screenshot: the signup form after "Sign Up" is clicked, showing the "6-digit Code" field -->
<img width="881" height="449" alt="image" src="https://github.com/user-attachments/assets/a889a318-778b-4a1e-9d36-12468f119e45" />


### Home page
Channels and direct messages on the left, the open conversation on the right.

<!-- Screenshot: logged in, with a channel open and a few messages visible -->
<img width="770" height="450" alt="image" src="https://github.com/user-attachments/assets/2390c4e6-6adb-4f16-9713-5ecd5c739b0e" />


### Friends
Send friend requests by username, accept or deny incoming requests, and manage your current friends.

<!-- Screenshot: the Friends page, showing "Send a Friend Request", incoming requests and "Current Friends" -->
<img width="770" height="450" alt="image" src="https://github.com/user-attachments/assets/63360e98-6756-4cd9-9d42-bc597830dbdf" />


## Tech stack

| Part | Built with |
|---|---|
| Frontend | React 18, React Router, MUI, `stream-chat-react` |
| Backend | Node.js 20, Express |
| Chat | [Stream Chat](https://getstream.io/chat/) for messaging and channels |
| Database | PostgreSQL 16 for user accounts and friend lists |
| Email | Nodemailer for verification codes |
| Hosting | Raspberry Pi 5, minikube (Kubernetes), Docker, Cloudflare Tunnel |

## How it's hosted

```
Browser ──HTTPS──▶ Cloudflare ──Cloudflare Tunnel──▶ Raspberry Pi 5
                                                       └─ minikube
                                                           ├─ web pod:      nginx (React app, /api proxy) + Node/Express backend
                                                           └─ postgres pod: PostgreSQL with a persistent volume
```

- **Two pods.** The frontend and backend run as two containers in one `web` pod and talk over `localhost`. PostgreSQL runs in its own pod with persistent storage.
- **HTTPS everywhere.** Cloudflare provides the TLS certificate and renews it automatically, and redirects any HTTP request to HTTPS.
- **No open ports.** The Pi connects out to Cloudflare through a tunnel, so the home network has no ports open and the server's IP address isn't public.
- **Small footprint.** The cluster is capped at 2 CPU cores and 2 GB of RAM, so it runs alongside other services on the Pi.

The full setup, from a fresh Pi to a live domain, is in **[DEPLOY.md](DEPLOY.md)**. The Kubernetes manifests are in [`k8s/`](k8s/).

## Project structure

```
TextPigeon/
├── textpigeon/        React frontend (Create React App) + nginx.conf + Dockerfile
├── Backend/           Express API: auth, friends, admin routes + Dockerfile
├── k8s/               Kubernetes manifests (namespace, config, postgres, web)
└── DEPLOY.md          Step-by-step guide for hosting on a Raspberry Pi 5
```

## Running locally

**Requirements:** Node.js 20+, PostgreSQL, and a free [Stream](https://getstream.io/) account.

1. **Database.** Create a database and the `pigeons` table. The SQL is in the `init.sql` section of [`k8s/01-config.yaml`](k8s/01-config.yaml).

2. **Backend.** Create `Backend/.env`:
   ```env
   PORT=5000
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=<your database>
   DB_USER=<your db user>
   DB_PASSWORD=<your db password>
   STREAM_APP_ID=<stream app id>
   STREAM_API_KEY=<stream api key>
   STREAM_SECRET=<stream secret>
   EMAIL=<gmail address used to send verification codes>
   EMAIL_PASS=<gmail app password>
   ```
   Then start it:
   ```bash
   cd Backend && npm install && npm run dev
   ```

3. **Frontend.** Create `textpigeon/.env`:
   ```env
   REACT_APP_STREAM_API_KEY=<stream api key>
   ```
   Then start it:
   ```bash
   cd textpigeon && npm install && npm start
   ```
   The app opens at http://localhost:3000. In development it calls the backend at `http://localhost:5000`.

## License

[MIT](LICENSE) © 2024 Alyan Qureshi
