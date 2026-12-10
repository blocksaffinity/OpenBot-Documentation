# OpenBot documentation
This repository contains the documentation site for [OpenBot](https://github.com/blocksaffinity/OpenBot), a modular Discord bot framework written in C#.

## View the docs online
Documentation is located at [blocksaffinity.com/OpenBot-Documentation/](https://blocksaffinity.com/OpenBot-Documentation/)

## Run the docs locally
Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Open the local address printed by Nuxt, usually <http://localhost:3000>. To build the site:

```bash
npm run build
```

## Content
Documentation pages live in `content/`. The site uses Docus, Nuxt Content, and Markdown with MDC components for its layout.

- `content/index.md` is the homepage.
- `content/1.getting-started/` covers installation, configuration, runtime files, modules, and troubleshooting.
- `content/2.essentials/` covers extension development, slash commands, and the public API.
- `content/3.extensions/` documents the official extension collection.

For details tied to a particular build, check the matching source code. API compatibility examples in these docs avoid pinning the pages to one release version.
