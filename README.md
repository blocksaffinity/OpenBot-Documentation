# OpenBot 1.0.0 documentation

This repository contains the documentation site for [OpenBot](https://github.com/blocksaffinity/OpenBot), a modular Discord bot framework written in C#/.NET. The current release is OpenBot and OpenBot.API 1.0.0.

## View the docs online

Documentation is located at [blocksaffinity.com/OpenBot-Documentation/](https://blocksaffinity.com/OpenBot-Documentation/)

## Run the docs locally

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Open the local address printed by Nuxt, usually <http://localhost:3000>. Build the production site with `npm run build`.

## Content

Pages live in `content/`. The site uses Docus, Nuxt Content, and Markdown with MDC components.

- `content/index.md` is the homepage and release overview.
- `content/1.getting-started/` covers installation, token and runtime configuration, files, modules, and troubleshooting.
- `content/2.essentials/` covers extensions, API compatibility, signatures, slash commands, configuration migrations, permissions, and diagnostics.
- `content/3.extensions/` documents the official OpenBot API 1.0.0 extensions.
- `content/4.release-notes/` contains the 1.0.0 changelog.

Build the site before publishing content changes. Release-specific examples use API version 1.0.0.
