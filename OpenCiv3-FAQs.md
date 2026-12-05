### What is OpenCiv3?
[See this project overview at CivFanatics](https://forums.civfanatics.com/threads/welcome-to-openciv3-new-players-start-here.674451/)

OpenCiv3 is an open-source, cross-platform, mod-oriented, modernized reimagining of Civilization III Conquests by the fan community. Built with the Godot Engine and C#, it has capabilities inspired by the best of the 4X genre and lessons learned from modding Civ III. Our vision is to make Civ III as it could have been, rebuilt for today's modders and players: removing arbitary limits, fixing broken features, expanding mod capabilities, and supporting modern graphics and platforms. A game that can go beyond Civ III but retain all of its gameplay and content.

OpenCiv3 is under active development and currently in a pre-alpha state. It is a rudimentary playable game but lacking many mechanics and late-game content, and errors are likely. Keep up with our development for the latest updates and opportunities to contribute!

OpenCiv3 is not a mod or patch for Civ III, it is not directly related to C3X, and it is not copying any of the original material from Civ III. It's a whole new game very like Civ III written from scratch, and allows you to load files from your local copy of Civ III for the most authentic playing experience.

### Is it a Civilization III mod?
No, it's a whole new game! It is inspired by Civ III, the prior attempts to improve Civ III, and our frustrations with Civ III. But it will go well beyond Civ III. OpenCiv3 is not to be confused with the Civ III executable mod C3X or other Civ III enhancements. This is an entirely new project written from scratch. It looks like Civ III because it is intended to be a platform for playing and expanding Civ III mod content, and optionally even uses your own local Civ III assets for a more authentic experience.

### Is it a Civ III clone?
Not exactly, but it will very closely resemble Civ III gameplay in its default state. We hope to borrow the best of features from classic and modern 4X in a more flexible game. There may even be game modes resembling other titles as well. OpenCiv3 is something between a game and an engine, built with mods in mind.

### Then what exactly are you building? How much will it differ from Civ III?
You could think of game remakes on a spectrum of divergence:

Port/Decompilation -> Clone -> Remaster -> Remake -> Spiritual Successor -> Inspired By

OpenCiv3 is somewhere between "Remaster" and "Remake": on the surface to a player, it will be very similar but look different (hopefully better) but under the hood will work quite differently. It's a whole new program written to mimic the original where it counts.

Our baseline objective is to recreate the Civ III playing experience with a completely free standalone game using assets from the community. Obviously we cannot (nor want to) duplicate the exact AI behavior, nor will we be able to mimic world generation to the point of being able to reuse seeds. Otherwise, the game "out of the box" should play mechanically as similarly to Civ III as we can make it, while exposing more options, information, and "quality of life" improvements. It will look and sound different, but very recognizable.

We will continue to allow you to directly import content from a local Civ III installation: the original game assets for a more authentic experience, or any saves and mods that you want to bring over. Imported content may be converted to our own formats to make it easier to reuse or improve further. We seek to be fully compatible with any content created for Civ III, and again for it to play as faithfully as possible aside from AI behavior.

The secondary objective is to create a game system that allows for modding without limits: much more parameterization and granular control of rules, avoidance of arbitrary caps and assumptions, support for modern high quality media formats, and the provision of APIs or SDKs for extending and modifying the code. OpenCiv3 mods should be able to do everything that was possible in Civ III and more through configuration alone, or employ custom code to go much further. Game systems and modding interfaces should be designed with consideration to the kinds of rules and features that the community has identified as desirable.

### Isn't this copyright infringement? Will you get shut down?
We are not lawyers nor can we predict their behavior, but the approach we are taking is sound and with precedent: According to US copyright law, game _mechanics_ are not copyrightable. We are not reusing or distributing any content from Civ III, but building a mechanically equivalent black-box reimplementation with all new media. We also avoid using the full name Civilization or any other specific trademark, and make no claim to anyone else's intellectual property. This is in line with other established Civ-inspired open source projects like [Freeciv](https://github.com/freeciv/freeciv) and [UnCiv](https://github.com/yairm210/Unciv). Check them out too!

### Hasn't this been tried before?
Yes, there have been several attempts to re-imagine Civ III in years past, to varying degrees of _flop_. We think it's worth trying again, with two important changes:

1. This is a fully open-source team project that anyone can contribute to or pick up later.
1. We're using a modern game engine (Godot) to reduce the workload.

Indeed, OpenCiv3 has already far surpassed its predecessors thanks to these advantages and the efforts of dedicated contributors.

### What does "C7" mean? Is it in reference to Civ 7?
C7 was the working title before OpenCiv3 was decided on, and is a silly acronym. It has no relation to Civ 7. You will still find many references to C7 in the source code, but please point out any you find visible in-game or in official docs. OpenCiv3 is the only official name for the project.

### Do I need to have Civ III? What if I can't run it?
Not anymore! As of the Dutch 1 release, OpenCiv3 can run in "Standalone Mode" without importing Civ III content. Eventually this will become the default, but for now we still strongly recommend importing from Civ III if you can. If you don't have a copy, it is available from [Steam](https://store.steampowered.com/app/3910/Sid_Meiers_Civilization_III_Complete/) or [GOG](https://www.gog.com/en/game/sid_meiers_civilization_iii_complete) for a pittance and only needs to be installed, not to run.

### Where will the final graphics and content come from if not from Civ III?
As we phase out using Civ III assets by default, we are incorporating all-original works sourced from the CivFanatics modding community, other free game resources, and new dedicated creations. It is CFC's stated policy that all content posted there is considered to be in the public domain; otherwise content we adopt must be freely licensed for reuse. We will strive to maintain artistic consistency with Civ III. You will always be able to import content from Civ III or its mods, with OpenCiv3's own assets as a fallback.

### Will I be able to reuse my Civ III mod content in OpenCiv3?
Yes! We intend for OpenCiv3 to be fully compatible with all Civ III artwork and even entire mods, while also using our own file formats for more advanced features. You can already use some of your own artwork by replacing the default files in your Civ III installation, or by directly pointing to it in OpenCiv3's Lua configuration files.

### Will you include my artwork in OpenCiv3?
For now we are mostly compiling released mod files from CFC, but also relying on a lot of placeholders. If you have relevant media that you fully own (ie, it is not derived from Firaxis or any other copyrighted work) and you would like to make it available in OpenCiv3, let us know and we will consider it. Ultimately we will need freely licensed or public domain content to replace almost all of the Civ III files. See our [Assets contribution policy](https://github.com/C7-Game/Assets/blob/main/CONTRIBUTING.md) for details on what we are looking for.

### Will you add feature X? How do I request a new feature?
Our baseline objective is to recreate the Civ III playing experience with mechanically faithful gameplay. The secondary objective is to design a much more flexible game architecture to allow modding without limits, enabling modders to create features that were not possible in Civ III. We are already adding modernization and quality of life enhancements to the game, but the idea is not necessarily to add new game mechanics ourselves but to design the game in a way to make them easily reconfigurable and extensible. If you have an idea about how this could be done, or a specific feature that you would like to be made possible through modding, we'll discuss it. Otherwise, we want to reach our baseline before starting to work on whole new systems.

### What sort of things will OpenCiv3 allow that Civ III does not?
On the surface, we're correcting for bugs, adding quality of life improvements, and using modern graphic formats. One of the big design themes is "avoiding arbitrary limits": allowing as many civilizations, culture groups, eras, etc as you want. We also look for opportunities to make the game more configurable. For example there may be more detailed map settings, building effects, or combat bonuses to work with. These are all things that would be exposed either in the game itself or in the basic mod interfaces. Lua scripting and possibly a future C# SDK then allow much more powerful modding for developers.

### How will OpenCiv3 mods work? What can we do with them?
It's too early to be very specific, but we plan to allow different tiers of modding depending on what you want to do:

Basic mod, map, and save data will be stored in JSON, a standardized human-readable text format. Much of what can be done in Civ III mods, plus many more options, will be available through these files and any editors we come up with.

Then there will be a mod API in the Lua scripting language, for more advanced cases like custom events, changing calculations, and specifying additional assets. There may also be a means of creating Godot mod packages specifically for the UI.

Finally there may be a software SDK for integrating new C# code into the core game code, or barring that the game will be open source so you can modify and share the whole thing.

OpenCiv3 mods may be a more modular concept as seen in many other games, where you can collect and apply any number of mods together across game sessions instead of selecting one mod to play as a scenario as in Civ III. In any case, you will be able to import and play whole Civ III mods which will be recreated as faithfully as we can, or do much more with native OpenCiv3 mods.

### When will OpenCiv3 be finished?
We don't know. Not anytime soon. This is a huge project and we're all working in our free time. We plan to make incremental releases for the foreseeable future. Watch this repo and our [CFC subforum](https://forums.civfanatics.com/forums/openciv3.604/watch), join [Discord](https://discord.gg/uwxUuWhM89), and bookmark the [project homepage](https://openciv3.org/) for updates.

### What are the different versions of OpenCiv3? When are they released?
We are following a simple versioning convention with incrementing version numbers (_Major_._Minor_), along with an alphabetical codename for each minor version or milestone (eg. v0.2 is "Carthage", v0.3 is "Dutch" and so on). At this point you don't need to care much about versioning: development is strictly linear and the differences between versions somewhat arbitrary. We try to make semi-regular numbered releases within a minor version. We declare a minor version finished and begin a new one when we feel there has been sufficient progress in an area to change our focus. You can always find the latest public release on our [homepage](https://openciv3.org/) or directly in [releases](https://github.com/C7-Game/OpenCiv3/releases), or you can log in to GitHub to access development builds for testing.

### Where can I play OpenCiv3? What if Civ III doesn't work on my computer?
OpenCiv3 is supported on modern 64-bit Windows, Mac, and Linux with [minimal hardware requirements](https://github.com/C7-Game/OpenCiv3#system-requirements). It supports loading media from Civ III, but Civ III does not need to run. The files only need to be present on the computer. Other platforms may be supported in future releases.

### Will it be free? What about the Civ III files?
OpenCiv3 will always be free and open-source, meaning anyone is allowed to make and share their own changes. No original Civ III or other restricted content will be included in the game; you "BYOG" if you choose. For now we do strongly recommend you have Civ III installed locally to import its assets, but eventually we will replace all content with our own for a fully stand-alone game.

### Will it have multiplayer?
Eventually we plan to add multiplayer support but it's not clear yet when or how that will be implemented. If that's important to you, let us know what you're looking for and if you're willing to help develop or test it.

### How can I help?
See our [contributing page](https://github.com/C7-Game/OpenCiv3/wiki/Contributing) for guidance, or the latest release thread [at CFC](https://forums.civfanatics.com/forums/openciv3.604/) for more detailed opportunities. Join our [Discord](https://discord.gg/uwxUuWhM89) where you can be pinged based on your skills. Most of the open issues are for development work, but there are other needs opening up too for 2D and sound artists, writers, testers, and more. Also, spread the word!

### What about money? Do you have funding?
For now, there is nothing that would be helped by adding money. All of the technologies and services that we use are free, and at our scale it's just not practical to hire contributors. We will consider crowdfunding options as the project matures, if we're able to make use of it for things like commissioned artwork or bug bounties. If you would like to donate money, please consider joining and [supporting CivFanatics!](https://forums.civfanatics.com/account/upgrades)

### Do you use or accept generative AI to make the game?
As of Dutch 1 and lacking any dedicated artists on the team, we are temporarily using some limited AI-generated graphics for placeholders in Standalone Mode where we could not easily find or vet suitable freely reusable substitutes. These files are prioritized for replacement, as we plan to eventually source all game assets from the modding community or OpenCiv3 contributors. If you would like to create, adapt, or help choose these assets, please join our [Discord](https://discord.gg/uwxUuWhM89) to get involved.

As far as AI-assisted coding, as of Dutch 2 [our contribution policies](https://github.com/C7-Game/OpenCiv3/wiki/Contributing) are still being formalized, but generally we prefer human authored code and expect contributors to understand their submissions and communicate for themselves. We do not accept PRs or issues submitted by AI agents, or based on recompilation of closed-source software. Large unsolicited AI-authored PRs or from "vibe coded" forks will not likely be reviewed.

### What if I have other questions? How do I contact the developers?
Ask away on our [CFC subforum](https://forums.civfanatics.com/forums/openciv3.604/) or in [Discord](https://discord.gg/uwxUuWhM89)!

### YUMBO?
Yes.