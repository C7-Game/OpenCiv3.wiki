Are you interested in becoming a contributor? OpenCiv3 is a public open source project licensed under [The MIT License](https://github.com/C7-Game/OpenCiv3/blob/Development/LICENSE), meaning anyone is allowed to contribute or make their own modified versions. Read on for an explanation of our policies and guidance on getting started.

# The Basics

OpenCiv3 is built on the open source Godot Engine available from [www.godotengine.org](http://www.godotengine.org/) and written in C# and Lua. Its source is maintained with git, and the official repository is currently hosted at https://github.com/C7-Game/OpenCiv3.git. Additional information about the project can be found at [www.openciv3.org](http://www.openciv3.org/).

This repository (OpenCiv3) is the main source repository and entry point for the project. It has a git submodule [Assets](https://github.com/C7-Game/Assets) for media files used in [standalone mode](Game-Assets), and third-party Godot addons are generally submoduled at their official repos. We also maintain the repo [pedia](https://github.com/C7-Game/pedia) for compiling in-game text, candidate assets, and other resources relevant to the project. If you would like to write content for the game contact us for access to that repo.

# Communication

Communication is key, and there are plenty of ways to do it. Questions, feedback, and suggestions are all welcome. This is a free time hobby project, so the number and speed of responses may vary. If you don't hear back from us in a few days by one method, try another.

Non-technical conversation around the game is encouraged in our sub-forum at the [Civilization Fanatics' Center ("CFC")](https://forums.civfanatics.com/forums/openciv3.604/). You can sign up with an account there to join the discussion. You may then click "Watch Forum" at the top of the page to automatically be notified of any new threads. The subforum is the best place for discussing the game or proposing new directions, where other players and fans can weigh in. CFC is also where long-form project updates are posted, and where the original OpenCiv3 founders met.

In depth technical discussion among developers happens here on GitHub under the [Discussions](https://github.com/C7-Game/OpenCiv3/discussions) section. These are cross-cutting conversations about things like architecture, development process, releases, and so on, as well as broader or less well defined features that merit discussion before being written into issues.

We strongly recommend you "watch" this repository to receive notifications for both issues and discussions:  click the drop-down next to "Watch" at the top right, then either "All Activity" or "Participating and @mentions" + "Custom -> Discussions". This will allow you to easily keep up to date with changes and conversations that may affect your work.

We also have a public [Discord server](https://discord.gg/uwxUuWhM89), where most of the developers and some players chat. If you're having trouble with something or just have a question, this is probably the quickest way to get a response.

# Scoping Work

While we do not currently have a formal roadmap or complete backlog, we are focused on reproducing Civ3 behavior as a baseline goal. Quality of life improvements, modding enhancements, and additional options are welcomed but we will not likely integrate all-new mechanics until after we have reached feature parity with Civ3. This will happen sometime in the future.

We maintain [open issues](https://github.com/C7-Game/OpenCiv3/issues) for suggested next tasks. These are labeled according to the type of work or technology (eg. Godot, data layer, art, bug) as well as [good first issues](https://github.com/C7-Game/OpenCiv3/issues?q=is%3Aissue+state%3Aopen+label%3A%22good+first+issue%22) which are recommended for new contributors. If you don't know what to work on, look there first.

**Note:** Since OpenCiv3 is still in early development, most open issues are programming tasks for C# and/or Godot developers. However as the project is maturing we have more opportunities for artwork, writing, QA, and more, but they are often not captured as issues here. Let us know what you would like to work on and assign yourself roles in our [Discord server](https://discord.gg/uwxUuWhM89) to be notified of opportunities.

We suggest opening an issue (or comment on an open one) to let us know you want to work on it and describe what you intend to do before implementing it. We may have reasons to defer certain features or ideas about how to expand on them.

If you have an idea that goes beyond how Civ3 works, please open an [issue](https://github.com/C7-Game/OpenCiv3/issues/new/choose) or [discussion thread](https://github.com/C7-Game/OpenCiv3/discussions/new/choose) to pitch your idea, or [talk to us directly](#Communication). We want to be sure that any such features are well thought out and integrated with how we want the game and mods to work.

# Content

OpenCiv3 is a public open source project and black-box reimplementation, and we are making an effort to keep it legally in the clear. **All content must be legitimately sourced and eligible for open source distribution.** See the [Assets repo](https://github.com/C7-Game/Assets/blob/main/CONTRIBUTING.md) for information on contributing media. [See below for the use of AI.](#AI-Policy)

DO NOT submit any files that come from Civ3 in whole or part. This includes modified graphics, saves and scenarios, Civilopedia content, etc. If a test needs to read a file, we have ways of hosting it elsewhere.

DO NOT use decompilation on Civ3 or other non-free software or submit code produced through such decompilation.

DO NOT submit code or other content that you do not own or is not licensed for open source distribution. If submitting open source code, call it out in your PR and include its license declaration and any other attribution. Such code should be compatible with the terms of the MIT License. You are responsible for vetting what you submit.

By submitting your own work to this repository you license it under our [MIT License](https://github.com/C7-Game/OpenCiv3/blob/Development/LICENSE) declaration. You retain copyright to your own work as an OpenCiv3 contributor.

In short, only include content that you are allowed to publish and that is compatible with the MIT License.

# Development Process

See [Developer Guide](Developer-Guide) for instructions on setting up your development environment to build and run the game. For the most part we use either JetBrains Rider or Visual Studio Code for working in C#, with the Godot editor for Godot-focused tasks and launching the project.

We have been using [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) de facto as our workflow with Development as the default branch. [Fork](https://github.com/C7-Game/OpenCiv3/fork) the repository, create a new branch off of [Development](https://github.com/C7-Game/OpenCiv3/tree/Development) to do your work, then [open a pull request](https://github.com/C7-Game/OpenCiv3/compare) (PR) back to Development. Describe the problem if any, your solution/implementation, and how to verify it works. Tests are appreciated, especially for bug fixes. Feel free to open a PR in Draft while you work so that we can see your progress.

While most of the "good first issue" tasks should result in fairly small change sets, please note that breaking larger work down into smaller changes when possible, and submitting a pull request as each is ready, will result in faster feedback and a quicker review than if you submit larger PRs. 

We are still working on PR and review guidelines. This project isn't anyone's day job, so please be patient, and post that you have a PR ready for review in one of the channels above so it's more visible.

If this is your first contribution or you are not already listed in the [credits](https://github.com/C7-Game/OpenCiv3/blob/Development/C7/Text/credits.txt), you may add yourself to the "Developers" or "Artists" lists as applicable in alphabetical order.

If you are [contributing assets](https://github.com/C7-Game/Assets/blob/main/CONTRIBUTING.md), create a branch on the Assets repo with your files and another branch on OpenCiv3 to update the Assets submodule along with any other changes such as file references in Lua, then open a PR for each. Alternatively you may provide the asset files to us directly through other channels and we will integrate them.

Consistent formatting cuts down on PR noise. Make sure to run the dotnet linter on your submission before pushing: our whitespace linting rules get enforced at build time. You can turn the following into an alternative build configuration or a hook in your IDE: 

```
dotnet format ./C7/C7.sln whitespace
```

When you feel your PR is ready, make sure that it is not in draft, that it is passing all workflows, and it has no conflicts with Development. It is recommended to merge from Development into your branch if there have been any updates in the interim. Contact a member of the development team if you need assistance with any of this.

Once you have demonstrated consistently good work and an understanding of our vision for the game, you may be invited to [join the development team](#Team-Integration).

# AI Policy

For source code contributions **OpenCiv3 follows the [Godot Engine AI policy](https://contributing.godotengine.org/en/latest/development/contribution_rules.html#ai-assisted-contributions)** which essentially says that the use of AI tools for reasonably sized programming tasks is permitted, but users are expected to understand and explain their contributions which will be held to the same standards as human written code.

This project is a labor of love. Enjoying the process of rebuilding a beloved game and having fun while doing it are important aspects of this project. We have a sense of how we want to approach things, what to include, and how to pace ourselves. We choose to build a big game one small piece at a time. Be mindful of how you engage with the project: don’t let an LLM loose on the codebase, don’t waste other people’s time with a wild Pull Request. Using AI to help with refactoring, debugging, tricky algorithms, or to generate code documentation or tests is fine, _as long as you understand what is going on and can explain your ideas clearly and concisely to others._ 

Use of **generative AI for media [assets](Game-Assets)** is discouraged, and should be limited to cases where usability demands resources which are not readily available or easily created. Before submitting genAI products, contributors should look for adequate [alternatives](https://github.com/C7-Game/pedia/wiki/Other-graphics) or consider bare essential placeholders. Any accepted files will be flagged and prioritized for replacement.

OpenCiv3 is primarily developed by and for the Civ3 modding community, as a modernized platform to showcase and extend existing mod content. Liberal use of genAI undercuts this purpose and bypasses opportunities to celebrate the work of community creators. Resources spent on genAI could be better put towards curating existing Civ3 mod assets.

# Team Integration

Once you've completed a few good contributions and shown a sense for how the project works, we may invite you to become a member of the development team. This will give you write access to the repo, allowing you to merge your own pull requests or approve and merge those of non-members. Asking questions and being engaged along the way is encouraged. Again, if you have any questions just ask a developer in one of the channels above.

We're still figuring out the best criteria and appropriate thresholds for adding people to the organization. Previously we added anyone who wanted to contribute, but as people came and went this became ineffective. Going forward, we'd like to follow Godot's example in having the people added to the development team be the core, long-term contributors with a strategic vision for the project.

# Workflow

**TBD**

* code review guidance
* kanban/project boards
* proposing a change
* scope and design decisions
* roadmap -> milestone/project board -> issues
* link to how to make a release