<p align="center">
  <img src=".github/rift-r.png" alt="Rift logo" width="160">
</p>

<h1 align="center">Riftlang</h1>

<p align="center">The scripting language for Rift games.</p>

<p align="center">
  <a href="https://playrift.co/docs/riftlang/">Docs</a> //
  <a href="https://playrift.co/download/forge/">Get Rift Forge</a> //
  <a href="https://playrift.co">Website</a>
</p>

<p align="center">
  <a href="https://discord.playrift.co"><img src=".github/discord.svg" alt="Join us on Discord" width="224"></a>
</p>

Riftlang is the scripting language for Rift games. You write `.rift` scripts that run on your game server: give
behaviour to an NPC or a door, react when a player logs in, and build the rules of your game. Riftlang comes with
Rift, so there is nothing extra to install.

Website and documentation: [playrift.co](https://playrift.co) //
[Riftlang docs](https://playrift.co/docs/riftlang/)

## What Riftlang looks like

A hook runs your code when something happens in the game. This script greets every player who logs in:

```kotlin
on_login { player, _ ->
  player.message("Welcome to the realm.")
}
```

A node script belongs to one thing you place in your world. This one gives an NPC a right-click option:

```kotlin
node<Npc>()

on_self_option("Talk-to") { player ->
  player.message("Hello, adventurer.")
}
```

Common Rift names like `on_login` and `player.message` are ready to use, with nothing to import.

## Who Riftlang is for

- Game makers building multiplayer RPGs with Rift and Rift Forge.
- Programmers coming from Java, JavaScript, TypeScript or Kotlin: Riftlang reads like the languages you know, with
  guides written for each.
- Beginners: a short script is a whole working feature, and errors explain the mistake in plain words.

## Getting started

1. Get Rift Forge from [playrift.co/download/forge](https://playrift.co/download/forge/).
2. Create a project: in Forge, `Project Manager`, then `New Project`.
3. Add a `.rift` file under `scripts/` and press Build.

Write scripts in Forge's script editor, with completion, hover help and error checking as you type.

## Learn Riftlang

- [Getting started with Riftlang](https://playrift.co/docs/riftlang/)
- [Riftlang tooling in 5 minutes](https://playrift.co/docs/riftlang/guides/riftlang-tooling-in-5-minutes/)
- Guides for [Java](https://playrift.co/docs/riftlang/guides/riftlang-for-java-programmers/),
  [JavaScript and TypeScript](https://playrift.co/docs/riftlang/guides/riftlang-for-js-ts-programmers/) and
  [Kotlin](https://playrift.co/docs/riftlang/guides/riftlang-for-kotlin-programmers/) programmers
- Reference: [basic syntax](https://playrift.co/docs/riftlang/reference/basic-syntax/),
  [control flow](https://playrift.co/docs/riftlang/reference/control-flow/),
  [functions and lambdas](https://playrift.co/docs/riftlang/reference/functions-and-lambdas/),
  [null safety](https://playrift.co/docs/riftlang/reference/null-safety/),
  [packages and imports](https://playrift.co/docs/riftlang/reference/packages-and-imports/)

## About this repository

This repository holds Riftlang's public releases. Each release lists what it contains; Riftlang itself ships inside
Rift, so updating Rift updates Riftlang.

Free to use in Rift games; no redistribution.

## Support

Questions, feedback and bug reports: [join us on Discord](https://discord.playrift.co).
