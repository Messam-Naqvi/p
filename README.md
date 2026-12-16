# Portfolio site (Next.js, early stage)

A portfolio site front end using Next.js 16 with the App Router, React 19, TypeScript and Tailwind 4. It is unfinished: there are three commits, and the page is made of a Hero section (animated typing of my name and two buttons), an About section and a Portfolio section, plus shared `Button`, `Card`, `Navbar` and `Ui` components. Styling is a mix of CSS modules and inline styles. The buttons are placeholders (for example "Get in Touch" only logs to the console).

The `backend/` folder is an Express 5 server in TypeScript that currently has one route, `GET /`, returning "Backend is running". Nothing in the front end calls it yet.

## Run it

```
# front end, http://localhost:3000
cd frontend && npm install && npm run dev

# backend, http://localhost:5000 (optional)
cd backend && npm install && npm run dev
```

The two `.env` files in the repo hold only a port, a front-end URL and the API URL. They contain no credentials. The committed `frontend/.next/` directory is Next.js build cache from local development and can be ignored.
