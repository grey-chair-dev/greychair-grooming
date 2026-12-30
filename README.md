# Grey Chair Grooming (demo)

Demo website for a family-owned dog groomer: services, prices, appointment requests and a grooming assistant.

<p align="center"><img src="docs/screenshot.png" width="760" alt="Home page of Grey Chair Grooming (demo)"></p>

## Run it

You need Node.js 18 or newer.

```bash
git clone https://github.com/grey-chair-dev/greychair-grooming.git
cd greychair-grooming
npm install
npm run dev
```

Open <http://localhost:3000>.

Optional: to try the grooming assistant, create `.env.local` with:

```bash
VITE_GEMINI_API_KEY=your_key_here
```

`npm run build` writes the static site to `dist/`, and `npm run preview` serves that build.

## What is in it

One page: hero, services and starting prices, testimonials, booking form and grooming assistant.

Built with React, TypeScript and Vite.

## Before you publish

- **Forms do not send anything.** Submitting only updates the page. Connect them to a form service or a server first.
- **The Gemini key ends up in the browser bundle.** Anyone can read it from the deployed site. Move the call behind a server, or restrict the key, before publishing.
