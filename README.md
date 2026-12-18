<p align="center">
    <img alt="Better /help Header" src="static/header.png">
</p>

<p align="center">
  <strong>A Minecraft mod that replaces <code>/help</code> with a clearer, interactable, paginated list.<br>
  Adds descriptions for commands and arguments, plus optional metadata from other mods.</strong>
</p>

<p align="center">
  <a href="https://betterhelp.expecticament.com"><img alt="documentation" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/documentation/ghpages_vector.svg"></a>
  <a href="https://github.com/expecticament/better-help"><img alt="github" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/available/github_vector.svg"></a>
  <a href="https://modrinth.com/mod/better-help"><img alt="modrinth" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/available/modrinth_vector.svg"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/better-help"><img alt="curseforge" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/available/curseforge_vector.svg"></a>
  <a href="https://ko-fi.com/expecticament"><img alt="kofi" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/donate/kofi-singular_vector.svg"></a>
</p>

***

<p align="center">
    <img alt="Hovering commands and switching pages in /help" src="static/help.gif">
</p>

## ✨ Features

Vanilla `/help` throws a hard-to-read wall of text at you with almost no useful detail. **Better /help** replaces it with something players can actually use.

- **Clear, paginated command list**: browse commands page by page instead of scrolling through a wall of text
- **Interactive output**: hover for details and click to navigate pages
- **Descriptions for commands and arguments**: most vanilla commands are covered, and arguments can have their own descriptions too
- **Simple mod integration**: other mods can add descriptions and metadata (like homepage links) using only their language files
- **Attribution**: when a description comes from another mod, players can see which mod the command is from
- **Suggestions**: `/help <command...>` autocompletes like typing the command itself, unlike vanilla `/help`
- **Server-side**: no client installation needed

## ⌨️ Usage

- `/help` - displays the paginated command list
- `/help <command...>` - shows help for a command or argument

Examples:

```text
/help
/help gamemode
/help advancement grant @s everything
```

## 📦 Installation

| Mod loader  | Required dependencies  |
|---|---|
| Fabric | [Fabric API](https://modrinth.com/mod/fabric-api) |
| NeoForge | None |

- **Singleplayer:** place the mod in your client's `mods` folder.
- **Server:** place the mod in your server's `mods` folder. Players don't need to install it.

You can download the mod from [Modrinth](https://modrinth.com/mod/better-help), [CurseForge](https://www.curseforge.com/minecraft/mc-mods/better-help), or [GitHub Releases](https://github.com/expecticament/better-help/releases).

## 🖼️ Screenshots
<p align="center">
  <img alt="Paginated /help command list" src="static/help.png" width="98.5%">
  <img alt="Argument descriptions" src="static/arguments.png" width="49%">
  <img alt="Mod attribution with a homepage link" src="static/attribution.png" width="49%">
</p>

## 💻 For mod developers

Add descriptions with your mod's language files - no dependency or API needed:

```json
{
  "examplemod.commands.examplecommand.description": "Description of your command.",
  "examplemod.commands.examplecommand.arg1.description": "Description of your argument."
}
```

> More details like key formats, argument paths, aliases and homepage link are covered in the [developer documentation](https://betterhelp.expecticament.com/docs/For%20Developers/Basics).

## ❓ FAQ

**If Better /help is installed on a server, do players also need to install it?**<br>
No. Better /help is a server-side mod.

**Does it work in singleplayer?**<br>
Yes.

**Will commands from other mods still show if the developer did not integrate with Better /help?**<br>
Yes, but without their descriptions or other metadata. Usage is still shown.

**Can I include it in a modpack?**<br>
Yes. No need to ask for permission.

## 🔨 Building from source

Requirements: a compatible JDK (see `java_version` in `gradle.properties`). [Eclipse Temurin](https://adoptium.net/) is recommended.

```bash
./gradlew build
```

Where to find the JARs:

| Module | Output |
|---|---|
| Fabric | `fabric/build/libs/` |
| NeoForge | `neoforge/build/libs/` |
