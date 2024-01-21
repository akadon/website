# Portfolio

Next.js portfolio site. Shows project cards in a grid with hover-reveal descriptions rendered from markdown. German UI.

## Stack

Next.js 12, TypeScript, React 18, Tailwind, Redux Toolkit, TanStack Query, react-markdown, Vercel Analytics.

## How it works

Project data lives in `public/db.json` (GitHub API format). Each project has an image (`public/<name>Image.jpg`) and a markdown description (`public/<name>README.md`). The API route at `/api` serves the JSON, React Query fetches it, and Cards renders a responsive 2-column grid.

Each card shows the project image as background. On hover, a panel slides up with the markdown description fetched via axios. Skeleton loading states for both images and text.

Hero section says "Willkommen zu Meinem Portfolio" over an animated gradient background (pink → blue, 30s loop) with staggered project image columns.

## Structure

```
pages/index.tsx       main page
pages/api/index.tsx   API route serving db.json
components/
  Hero.tsx            landing section with animated background
  Cards.tsx           grid container, React Query data fetching
  Card.tsx            hover-reveal card with image + markdown
  Filter.tsx          placeholder (unused)
  Nav.tsx, Footer.tsx, Skeleton.tsx
public/
  db.json             project metadata
  *Image.jpg          project thumbnails
  *README.md          project descriptions (markdown)
styles/globals.css    gradient animation, text outline effects
```

## Run

```bash
npm install
npm run dev
```

Dev server on `localhost:3000`.
