This guide is intended for core project team members, who are making future releases such as "Carthage", "Dutch", and "Egypt".

Steps:

1. Gain consensus that it's the right time for a release.  Likely via CFC discussion.
2. [Update the title screen if need be](https://github.com/C7-Game/Prototype/wiki/Title-Screen-Image-Creation).  If there's a new image, make sure to upload and link the Krita template to that page.
3. Go to the [Export C7 Action Page](https://github.com/C7-Game/Prototype/actions/workflows/export-c7.yml).  Fill it in similar to the following:

![image](https://user-images.githubusercontent.com/5287977/159768628-afb08340-2e29-4db4-a9e9-f3642d65740f.png)

The branch should either be Development, or an agreed-upon branch for the release; uncheck the check box below that to make it a "release" release (which is significantly smaller, and doesn't include a command prompt window when launched); use a format similar to what is screenshotted for the name, and uncheck the last two check boxes.  Then click Run Workflow.

4. Wait until the workflow completes; this takes about two minutes.  Download the artifacts for all platforms locally.
5. Run the artifact for your platform to make sure it works as expected.  For Babylon, I found an packaging problem at this step, so don't skip it!
6. Go to the [releases page](https://github.com/C7-Game/Prototype/releases) and click "Draft Release".
7. Click "Choose a tag", and enter a tag name in the format v0.2-carthage.  Make sure it matches up to the appropriate branch for the release.
7. Add title/description.  You can open the edit screen from the prior release to copy its contents.
9. Upload the artifacts for all platforms.  Leave the check boxes below that area unchecked.
10. Create a thread at CFC announcing the release, with [Release] at the start of the title.  There should have already been some discussion about the contents ahead of the release.  Ask Quintillus to make it a sticky in the forum so it stays visible, or if he's not available, one of the other Civ3 mods (Lanzelot, Laurana Kanan, or Blake00).
11. **Update https://github.com/C7-Game/c7-game.github.io to note the latest release, probably using the same format as on the Releases page in step 7.**
12. Share the update news on the [Discord server](https://discord.com/channels/909680526498082837/909680526498082839).
13. Go to the [projects page](https://github.com/C7-Game/Prototype/projects) and close the project corresponding to the just-completed release.

That's it!  Not quite as easy as 1-2-3, but it shouldn't be too tricky.

Going forward, we may also expand our number of places where we share the news.  If you are interested in being the release manager/publicist, let us know!