# Katie Nowak's Personal Website

This repository contains my personal website, built with [Astro](https://astro.build) and
Tailwind CSS. It is a place for my profile, writing, and projects.

## Development

Install dependencies:

```bash
npm install
```

Start the local development server:

```bash
npm run dev
```

The development server is available at `http://localhost:4321` by default.

## Useful Commands

| Command           | Action                                 |
| ----------------- | -------------------------------------- |
| `npm run dev`     | Start the local development server     |
| `npm run build`   | Build the production site into `dist/` |
| `npm run preview` | Preview the production build           |
| `npm run check`   | Run Astro and Biome checks             |

## Content

- Posts are stored in `content/posts/`.
- Notes are stored in `content/notes/`.
- Tag content is stored in `content/tags/`.
- Site identity, navigation, and theme settings are in `src/site.config.ts`.
- Custom styles are in `src/styles/global.css`.

The current public assets include custom flower artwork made from a photo I took of my grandma's flower garden, a social card, profile photo, and social
logos. Replace them in `public/` when updating the site's branding.

## Credits

This website is based on
[Astro Cactus](https://github.com/chrismwilliams/astro-theme-cactus) by Chris Williams.
Astro Cactus is also inspired by [Hexo Theme Cactus](https://github.com/probberechts/hexo-theme-cactus).

The site's color theming was inspired by
[Pink-Cat-Boo Theme](https://marketplace.visualstudio.com/items?itemName=ftsamoyed.theme-pink-cat-boo)
by Fiona Fan.

The original Astro Cactus project is available under the MIT License.
