---
seo:
  title: OpenBot documentation
  description: OpenBot 1.0.0 setup, extension development, slash commands, diagnostics, and official extensions.
---

::u-page-hero
#title
OpenBot

#description
OpenBot 1.0.0 is a stable modular Discord bot framework written in C#/.NET.

Use this guide to run OpenBot, configure your bot, or build an extension with the OpenBot API.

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
  Use the OpenBot.API project for extension lifecycle hooks, slash commands, configuration, module access, events, and logging.
  :::

  :::u-page-feature
  ---
  icon: i-lucide-terminal-square
  to: /extensions/official-extensions
  ---
  #title
  Official extensions

  #description
  Explore extensions for suggestions, polls, server tools, counting, welcome messages, and role permissions.
  :::
::

::tip
See the [extension walkthrough](/essentials/extension), [slash command guide](/essentials/slash-commands), and [official extension catalog](/extensions/official-extensions) to start building or installing features.
::
