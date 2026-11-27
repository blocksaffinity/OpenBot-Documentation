---
seo:
  title: OpenBot documentation
  description: Setup and developer documentation for the OpenBot Discord bot framework.
---

::u-page-hero
#title
OpenBot

#description
A modular Discord bot framework written in C#.

Use this guide to run OpenBot, configure your bot, or build an extension against the OpenBot API.

#links
  :::u-button
  ---
  color: neutral
  size: xl
  to: /getting-started/introduction
  trailing-icon: i-lucide-arrow-right
  ---
  Get started
  :::

  :::u-button
  ---
  color: neutral
  icon: simple-icons-github
  size: xl
  to: https://github.com/blocksaffinity/OpenBot
  variant: outline
  ---
  View source
  :::
::

::u-page-section
#title
What you can do with OpenBot

#features
  :::u-page-feature
  ---
  icon: i-lucide-boxes
  ---
  #title
  Modular core

  #description
  OpenBot starts the Discord connection, configuration, logging, and extension manager as separate modules.
  :::

  :::u-page-feature
  ---
  icon: i-lucide-puzzle
  ---
  #title
  Add extensions

  #description
  Load compiled C# extensions from the OpenBot data directory without editing the core application.
  :::

  :::u-page-feature
  ---
  icon: i-lucide-code-xml
  ---
  #title
  Build with the API

  #description
  Use the OpenBot.API project for extension lifecycle hooks, configuration, module access, events, and logging.
  :::
::

::note
OpenBot is currently in beta. Its APIs and configuration can change between releases.
::
