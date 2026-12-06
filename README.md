<p align="center">
  <img src=".github/assets/logo.svg" alt="enes.sh logo" width="160">
</p>

<h1 align="center">enes.sh</h1>

<p align="center">
  Source for enes.sh, a personal site for writing in English and Turkish.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#writing-thoughts">Writing thoughts</a> ·
  <a href="#project-structure">Project structure</a>
</p>

enes.sh is a Next.js App Router site. Posts, called thoughts, are MDX files in the repository. The home page lists the thoughts for the current language with their title and date.

## Features

- **Thoughts written in MDX.** Each post is an `.mdx` file that exports its own `metadata` (title, date, description).
- **Two languages.** English (`en`, default) and Turkish (`tr`) through `next-intl`. The default language has no URL prefix; Turkish lives under `/tr`.
- **Per-language content.** Thoughts are read from `docs/thoughts/<locale>/`, so each language has its own posts.
- **Translated UI strings** in `app/features/localization/messages/en.json` and `tr.json`.

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Content | MDX via `@next/mdx`, `@mdx-js/loader`, `@mdx-js/react` |
| Localization | `next-intl` 4 |
| Styling | Tailwind CSS 4, shadcn/ui config (new-york, neutral), `lucide-react` icons |
| Tooling | ESLint, Husky, commitlint (Conventional Commits) |
| Package manager | Bun (`bun.lockb`) |

## Getting started

Install dependencies:

```bash
bun install
```

Start the development server on [http://localhost:3000](http://localhost:3000):

```bash
bun dev
```

Other scripts from `package.json`:

| Command | What it does |
|---|---|
| `bun run build` | Production build |
| `bun run start` | Serve the production build |
| `bun run lint` | Run ESLint through `next lint` |

`bun install` also runs `husky` (the `prepare` script). The pre-commit hook runs `bun test`. Commit messages follow Conventional Commits (`commitlint.config.ts`).

## Writing thoughts

Add an MDX file per language under `docs/thoughts/`:

```
docs/thoughts/en/my-post.mdx
docs/thoughts/tr/my-post.mdx
```

The file name becomes the slug. Every file must export `metadata`, or the build throws an error:

```mdx
export const metadata = {
  title: "My post",
  date: "2025.01.31",
  description: "One line about the post.",
}

# My post
```

## Project structure

```
app/
  [locale]/            Localized layout and home page
  features/
    localization/      next-intl routing, request config, messages
    mdx/               MDX loader for files under docs/
    thought/           Thought type and getAllThoughts
  utils/cn.ts          Class name helper
docs/thoughts/         MDX posts, one folder per locale
middleware.ts          next-intl locale middleware
mdx-components.tsx     MDX component mapping
```
