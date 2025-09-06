# X Clone

A super-simple Twitter/X-style microblog built for my **Front End Now** coursework and portfolio.  
Tech stack: **Next.js**, **Firebase**, **TypeScript**, and **Sass (SCSS)**.

## Features (minimal)
- Basic timeline/feed UI
- Create posts (“tweets”)
- (Optional) Firebase Auth + Firestore for real-time data
- Responsive styles with SCSS modules

## Tech
- Next.js (React)
- TypeScript
- Firebase (Auth + Firestore)
- Sass (SCSS)

## Getting Started
1. **Install**
   ```bash
   npm install
   # or: pnpm install / yarn
Env vars — create .env.local with your Firebase config:

bash
Copy code
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=...
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
# Optional:
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=...
Run dev

bash
Copy code
npm run dev
Open http://localhost:3000.

Scripts
dev – start local dev server

build – production build

start – run production server

lint – lint the codebase

Made for Front End Now coursework • Feel free to fork and tinker 🚀