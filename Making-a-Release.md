_Guidance for the core project team on how to publish an official OpenCiv3 release._

# OpenCiv3 Release Process

1. Gain consensus that it's the right time for a release. If things are in flux, identify a cutoff date/scope and get everything relevant merged into Development.
2. Update the title screen if need be, see below for separate guidance. If there's a new image, make sure to provide any working files that were edited.
3. Go to the [Export C7 Action Page](https://github.com/C7-Game/Prototype/actions/workflows/export-c7.yml).  Fill it in similar to the following:

![image](https://user-images.githubusercontent.com/5287977/159768628-afb08340-2e29-4db4-a9e9-f3642d65740f.png)

The branch should either be Development, or an agreed-upon branch for the release (note that the release must be made from the head of a branch); uncheck the check box below that to make it a "release" release (which is significantly smaller, and doesn't include a command prompt window when launched); use a format similar to what is screenshotted for the name, and uncheck the last two check boxes.  Then click Run Workflow.

4. Wait until the workflow completes; this takes a few minutes.  Download the artifacts for all platforms locally.
5. Have someone smoke test the build on each platform: start a game, click through screens, check for newly added files/assets, etc.
6. Write up the [content](#content) for the release notes and announcements.

If you want to one-shot this for a quick rollout, prepare the content for all of the below and then perform these steps in immediate succession:

7. Go to the [releases page](https://github.com/C7-Game/OpenCiv3/releases) and click "Draft Release".
8. Click "Choose a tag", and enter a tag name in the format `v0.#-milestone-#` eg. `v0.3-dutch-2`.  Make sure it matches up to the appropriate branch for the release, typically Development.
9. Add title/description.  You can open the edit screen from the prior release to copy its contents. You can also come back to this later to edit the description.
10. Upload the artifacts for all platforms that you downloaded in step 4.  Leave the check boxes below that area unchecked. You can wait to actually create the release until you have the thread URL from the next step, since that is not fully predictable.
11. Create a thread at CFC announcing the release, with [Release] at the start of the title.  There should have already been some discussion about the contents ahead of the release. Be sure to include a link to the website for the download. Copy the thread URL. Ask a Civ3 moderator (Quintillus, Lanzelot, Laurana Kanan, or Blake00) to sticky this thread instead of the previous one.
12. Edit a link to the CFC thread into the release description, or create it if you didn't already. Copy the release URL also.
13. Update the website [index page](https://github.com/C7-Game/c7-game.github.io/blob/main/index.md) by pushing/merging to main to include a note on the new release and any updates to the technical information. Include the link to the CFC thread, and the link to the actual release in the Download section.
14. Share the update news with a link to the CFC thread on the Discord announcement channel using a similar format to previous release announcements and tag @everyone.  
15. Share the CFC thread and/or Discord announcement as applicable to other identified audiences: the Civ3 C&C updates thread, Suede's server, r/civ3, r/godot, etc.
16. Go to the [projects page](https://github.com/C7-Game/OpenCiv3/projects) and close the project corresponding to the just-completed release.
17. Remember to congratulate and thank everyone who helped create this release.

That's it!  Not quite as easy as 1-2-3, but it shouldn't be too tricky.

# Content

There are several pieces of content to write up for different platforms with each release. In general they are formatted something like this. Refer to [Boilerplate](#Boilerplate) for some of the literal text blocks to be included.

## GitHub release

This is the actual release entry with the downloadable artifacts.

Tag name format: `v0.#-milestone(-#)` eg. v0.3-dutch-2

Title format: `v0.# Milestone (#)` eg. v0.3 Dutch 2

Description:

{brief blurb explaining the scope and major highlights - see previous releases for examples}

For release notes and discussion, see the CFC release thread (link)

{mirror the latest Install section and below from the website markdown verbatim}

## CFC release thread

[If you're just joining us, check out this introduction thread for an overview of the OpenCiv3 project.](https://forums.civfanatics.com/threads/welcome-to-openciv3-new-players-start-here.674451/)

{project logo}

{brief hype}

{prominent link to get it from the website}

{highlights with a big picture}

{other news/status}

{summarized list of features/changes with some example pictures}

{call to action and thanks}

## Website

{header: date - release name}

{brief blurb explaining the scope and major highlights - may be the same as the release itself}

{nice big picture - may be the same as the CFC thread}

**Download**

{update the name & link, and surrounding text as necessary}

**Install**

{update everything below here as necessary & sync with release description}

## CFC updates thread

Link to the release thread with some language similar to the highlight blurb and remind people (how) to get involved

## Discord announcement

Include the full release name "OpenCiv3 <Milestone #>", something similar to the highlight blurb from the release description, a link to the CFC thread, a link to the website, a link to the CFC welcome thread for newcomers, and @everyone. Consider immediately following up with an updated call to action message explaining how to get involved via Discord and any current needs. Basically, follow the pattern of previous announcements.

## Reddit and other external posts

Be creative, but link directly to the CFC release thread, or forward our Discord announcement post to other servers

# Creating a Title Screen

_How to create a title screen and notes on working with the title screen creation file, which is a bit sizeable for checking in to Git repeatedly._

## Choosing an image

The image should, of course, be related to the theme of the release.  It should also be freely licensable.  A couple good options for that are Wikimedia Commons, and Bing Image Search, which allows filtering both by license and by size of the image.  Preferably, it should also be high resolution, at least 1920x1080, and the higher the better.  It should also be as close to 16:9 as possible, but at least 4:3.  We can crop it if necessary, but portrait orientation images are going to be challenging to use on the main screen.

This is a task that can be done by a non-technical person.  If there are multiple good candidates and enough time before the release, choose a couple top contenders and put them in a poll at CFC to choose the winning candidate.

## Generating the title screen

The background screen lives at https://github.com/C7-Game/Prototype/blob/Development/C7/Title_Screen.jpg .  But we haven't just been creating it from scratch each time.

Instead, we have a [Krita](https://krita.org/en/) template file.  Krita is an image editing program that supports layers, runs on Linux/Windows/Mac, is free, and has a friendlier user interface than GIMP.  The large-scale template (which includes the Babylon image) can be [downloaded here](https://ajtjp.com/software/C7/Title_Screen.kra) (57 MB), and a smaller-scale template (which includes the Carthage Preview image) is located within the repo, at https://github.com/C7-Game/Prototype/blob/Development/C7/Title_Screen.kra.  The Babylon one uses a high-rest (close to 4K image), whereas the Carthage one uses a roughly 720p image.  Choose the one that more closely matches the resolution for your release's image to have less scaling work.

## Updating Text (only)

_As of Dutch, the title text is part of the scene layout. The following steps are not needed unless text or other customization is put back into the background image._

If you only need to update the text, e.g. changing Preview 2 to Preview 3, you can simply open the Krita template, double-click on where it says Preview 2, and change the text.   Then go to File -> Export to create the JPG; choose JPG from the long list of exportable formats.  The default 80% quality has been a decent compromise between file size and quality.

Saving and re-uploading the Krita template is not necessary in this case as it won't save anyone any time in the future, but make sure to commit the new JPG.

## Updating the Background Image

Once you've got Krita installed and the template downloaded, you'll see two layers on the right side, middle of the screen:

![image](https://user-images.githubusercontent.com/5287977/162247434-8da228a8-5dcf-44cf-8880-e08ded6afd61.png)

"Title" contains the text and should always be the topmost layer.  The other layer is the background image.

If you open a new background image in another program, such as Microsoft Paint, and copy the whole thing, and paste it in Krita, it will automatically create a new layer for it.  It will ask about color mode; select Web.  Give it a sensible name, such as "[Milestone] Background".

Next, hide the existing background image.  Then click on the "Title" layer, make sure the arrow tool (upper-leftmost on the left side panel) is selected, which it should be by default, drag a very large selection area around all the text, and drag it so it overlaps the upper-left area of the background.  It will probably be too big or too small, but that's okay, that can be fixed.

If the new background is smaller than the old one, now select that "[Milestone] Background" layer, and then go to the "Image" menu and select "Trim to Current Layer".

Now, select the text tool ("T", to the right of the arrow tool), and start adjusting the text by double-clicking on each element.  You'll likely need to tweak the size.  One gotcha is that if you just change the size in the dropdown, it won't apply - you have to select the font first.

![image](https://user-images.githubusercontent.com/5287977/162249912-64f8c3c3-5505-4f3a-842c-5b5be076ded5.png)

Each release should also have a font color, and a different font for the release name.  If we plan to have multiple releases for a milestone (which we will), also include an indicator of which release this is, so it's easy for users to report which version they are using in bug reports.

Once it's done, you can select the old background layer and delete it with the trash can in the lower-right of the layer area.

Then do a File -> Save to save the Krita file locally, and then File -> Export to create the JPG; choose JPG from the long list of exportable formats.  The default 80% quality has been a decent compromise between file size and quality.

## Right-sizing the image

C7 will automatically resize the image.  So as long as it's approximately the right aspect ratio, it will be fine.

However, you may need to tweak where the main menu buttons appear.  This can be done by opening MainMenu.cs, and tweaking the MENU_OFFSET_FROM_TOP and MENU_OFFSET_FROM_LEFT values, and then restarting C7 to see how it looks.

As of this point (April 2022), there will still be some unavoidable issues due to the menu button position being absolute, and the image text dimensions being relative to the screen size.  When in doubt, optimize for the default main menu size.  At some point in the future we will likely enhance either the button positioning or the text positioning to adjust more intelligently, and fix that scaling issue.