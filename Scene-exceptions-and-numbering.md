**What are Scene exceptions.?**

Scene exceptions are names that are used by the "scene" (release groups and unloaders of shows).
Sometimes a show is called different by the indexer (Tvdb & TVRage) than the torrents/nzb's files.
For example a show is called `Pawn Star$` on the indexer, but the uploaded files are named `Pawn Stars`
When this is the case SickRage cant detect the torrents/nzb's files and they will be skipped. Than a a scene exception is the solution.

To add a Scene exception go to the Show and click on the edit button. You will see a field called scene exception. Add the desired scene name and save the settings. 
On the next search SickRage will use the newly added scene exception name in its search and should find the show/episodes.

We have try'd to automate this process as much as we could by adding scene exception lists. So for known problematic shows SickRage does automatically add those names.
However there are still shows that require manual adding the scene exception name. 
So when you have a show that requires a manual scene exception please submit a Pull Request to one of the 2 scene exception lists (TVDB or TVRage) in out repository's. This also helps others users that experience this problem.

**What is Scene numbering?**

Sometimes release groups and uploaders use different episode numbers than an indexer like TVdb or TVRage does. When that happens Sickrage can have problems downloading the correct episode.
To get around that problem there is the posibility to add Scene numbers.
This can be done manually or automatically. The last is done with the help of thexem.de.
If you take the show `Pawn Stars` as example http://thexem.de/xem/show/1759 you see that different episode numbers are used by the indexers, but that thexem.de renames/links them to the correct number so that SickRage find the episode.
If there are problematic shows that use a different numbering scheme than please consider adding those on thexem.de so that other users can also profit from the change and dont need to manually add it locally. 


