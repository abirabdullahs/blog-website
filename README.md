# Editorial Blog

A blog with its own admin panel and a reading focused public site.

Live: https://blog-website-brown-nu.vercel.app

## Features

- Rich text editor (Tiptap) with images, tables, code blocks and YouTube embeds
- Categories, tags and search
- Table of contents and reading progress bar
- Likes and comments
- Sitemap and structured data for search engines

## Tech stack

- Next.js, TypeScript, Tailwind CSS
- PostgreSQL (Neon) with Drizzle ORM
- NextAuth

## Getting started

```bash
git clone https://github.com/abirabdullahs/blog-website.git
cd blog-website
npm install
cp .env.example .env.local
npm run dev
```

Set `DATABASE_URL`, `NEXTAUTH_SECRET`, `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env.local`.

## Author

[Abir Abdullah](https://github.com/abirabdullahs), CSE, BUET
