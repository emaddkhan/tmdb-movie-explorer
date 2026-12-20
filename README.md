# TMDB Movie Explorer

A movie discovery web app built with **React, Vite and Tailwind CSS**, powered by [The Movie Database (TMDB) API](https://www.themoviedb.org/). Browse movies and TV shows, open rich detail pages with cast and media, explore people, and search — with artwork-driven colour theming on detail pages.

Built by [Emad Khan](https://github.com/emaddkhan).

## Features

- **Home page** — hero banner, curated movie sections, trailer section and search
- **Movies & TV pages** — browsable listings with movie cards and rating indicators
- **Movie detail page** — banner, sidebar facts, cast section, media section, similar movies, trailer playback and mood/watch buttons
- **Person page** — actor/person details with pagination
- **Search** — find movies from the navbar/home search
- **Artwork colour extraction** — dominant colours are pulled from poster/backdrop art (ColorThief / node-vibrant) to theme detail pages
- Client-side routing with React Router; fully component-based UI (30+ components)

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 18 + Vite |
| Styling | Tailwind CSS 4 |
| Routing | React Router 7 |
| Data | TMDB API |
| Extras | react-icons, ColorThief, node-vibrant |

## Project structure

```
src/
  api/          TMDB API client, config and movie endpoints
  pages/        Home, Movies, Tv, MovieDetails, Person, Award
  components/   Navbar, banners, cards, detail-page sections, search, footer…
  assets/       Local artwork and icons
public/         Favicon and static icons
```

## Getting started

### Prerequisites
- Node.js (LTS) and npm
- A free TMDB API key from [themoviedb.org](https://www.themoviedb.org/settings/api)

### Setup
```bash
npm install
cp .env.example .env   # add your TMDB key as VITE_TMDB_KEY
npm run dev
```

### Environment variables
- `VITE_TMDB_KEY` — your TMDB API key (see [`.env.example`](.env.example)). Never commit a real `.env`.

### Scripts
```bash
npm run dev       # development server
npm run build     # production build
npm run preview   # preview the production build
npm run lint      # ESLint
```

## Author

**Emad Khan** — Software Engineering student & developer
- GitHub: [@emaddkhan](https://github.com/emaddkhan)
- LinkedIn: [emad-khan-38046329b](https://www.linkedin.com/in/emad-khan-38046329b/)

---
**Portfolio:** [emaddkhan.vercel.app](https://emaddkhan.vercel.app) — Emad Khan, Frontend & React Developer
