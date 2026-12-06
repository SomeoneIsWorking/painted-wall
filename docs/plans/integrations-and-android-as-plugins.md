# Integrations as plugins, and Android apps as a plugin

Asked 2026-12-03 (device not stated): "add new plan for plugins, we can make existing integrations
as plugin, and I wanna add android support as a plugin, Android support mainly came to me as an
idea to add YouTube for example that can also be used via controller so I guess Android's YouTube
fits here"

Then, the same day: "I don't think Lua will work here or maybe I'm wrong, I was thinking like C++
libraries as plugins"

Then, 2026-12-06 (device not stated), after the iOS answer: "Okay in that case we can either
discard iOS or make it so we bundle a few things in it. I want to make a plugin system and a
dependency system and a system like asking for prompt for example I try to do anything like add
Epic library and it will ask me Epic plugin is not installed, would you like to install and then
I'll use sign in via browser for example and it will ask me to download the browser plugin and like
cookie import plugin if they wanna import browser cookies so they can use their existing login,
what do you think?"

## To build

- One C++ plugin interface (a library source, a store that installs, a runner, its settings
  page), and the existing integrations (Steam, Epic, GOG, LAN, the other library sources and
  launchers) rewritten as C++ plugins behind it, listed and turned on or off in Settings ›
  Plugins instead of a separate list of integrations. Lua plugins (`docs/design/lua-plugins.md`)
  stay for small sandboxed ones a user adds.
- An Android plugin: Android apps run here and show in the library like games, started and
  closed like one. The first one is YouTube, the Android app because it is made for a controller.
- Plugins that depend on plugins, installed on demand: an action that needs a plugin not
  installed asks to install it ("Epic plugin is not installed, would you like to install"), and
  the plugins it needs come with it. Sign-in through the browser asks for the browser plugin;
  importing another browser's cookies to keep an existing login asks for the cookie import plugin.
  The player, the same day: "Well browser isn't absolutely necessary for epic because maybe they
  are already signed into Epic Games Launcher or Legendary or Heroic, in that case we can copy the
  login from them". So a store's sign-in is one of several ways, each its own plugin: copying the
  login from a launcher already signed in (Epic Games Launcher, Legendary, Heroic), or the browser.
  A plugin needs one of a set, not each of them, and the prompt offers what is found here first.
  A copied login is copied only after the player says yes, kept in the secret store with
  Painted Wall's other secrets, and never logged (agreed 2026-12-06: "Yeah obviously").
- iOS: dropped, or a build that bundles a few plugins inside the signed app (undecided).
- What the plugin API lacks for either (a store that installs and launches, a runner that is not
  an emulator) is added to the API, not worked around inside the shell.

## Open

- Which Android runtime the plugin drives on Linux (Waydroid, an emulator image) and on the
  Ally, and that no runtime ships inside Painted Wall (downloads only).
- Whether C++ plugins are built into Painted Wall (one binary, each plugin a module it can turn
  off) or loaded as shared libraries at run time; the second needs a stable C ABI, one build per
  platform, and on iOS only what ships inside the signed app loads: a plugin there is a framework
  bundled at build time, as RetroArch bundles its cores, never one downloaded later. The player
  asked, 2026-12-06: "You said C++ plugins won't work on iOS but how does RetroArch handle cores
  on iOS then?"
- Which integrations move first, and whether a built-in integration's speed or access needs
  native code behind the plugin.

Then, 2026-12-03: "I'm not sure about the plugins for now, you can remove the Lua things since
nothing uses it or we can keep Lua for Lua appropriate operations". Lua stays: the bundled
`eden-playtime` plugin (`assets/plugins/`) reports Eden's Switch play time through it.

## Status

On hold until the user decides on plugins.
