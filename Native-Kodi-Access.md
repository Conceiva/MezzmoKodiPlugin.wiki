Beginning with versions 1.1.5.5 and 2.1.5.5 the Mezzmo Kodi addon offers significant improvements accessing Mezzmo video content via the native Kodi skin interface.  This is done via additional Kodi database updates for artwork and other metadata via the background sync process and adding many of the context menu options available via the normal Mezzmo GUI. Note that native mode is only available when accessing a Mezzmo server and not other uPNP servers.  This is due to native mode requiring Kodi database updates which are only available via the sync process with Mezzmo servers. [Other uPNP](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/uPNP-Server-Support) server content is accessible via the addon GUI mode. 

Last updated June 25, 2022 
     
**Note that native mode is disabled by default.  When enabling native mode in the [addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) you will need to initially wait for the daily sync process to update the format of Mezzmo data written to the Kodi database.  You can speed up the process by clearing the Mezzmo data in the Kodi DB from the [addon settings.](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control)**

### Native View

From the normal Kodi skins you can play your favorite video content and will see the normal bookmark and playcount indicators, if enabled in the Mezmo Kodi [addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode). 

![native_kodi1](https://user-images.githubusercontent.com/63779136/168547595-22af87b9-9054-4d66-93ad-36a020c1d491.jpg)

### Context Menu

You can right click on your video items to see an additional set of Mezzmo functions available under the Mezzmo menu.  Use these instead of the normal Kodi context menu items (for watched flags and resume positions) to interact with your Mezzmo server content.

![native_kodi2](https://user-images.githubusercontent.com/63779136/168548935-bc3acdeb-7476-4ac1-b386-057b47a3ab2d.jpg)

![native_kodi3](https://user-images.githubusercontent.com/63779136/168549169-fc4fd4c2-39b7-4d68-bfa6-bb059c4538a1.jpg)

**Mezzmo Mark Watched** - Sets Mezzmo and Kodi play counters to 1 for the selected item.  <br>
**Mezzmo Mark Unwatched**  -   Sets Mezzmo and Kodi play counters to 0 and clears the last played time and bookmark / resume position for the selected item.   <br>
**Mezzmo Movie Trailers**  - Selects which [movie trailer](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers) to view, if enabled in the Mezzmo Kodi [Addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view). <br> 
**Mezzmo Clear Bookmark** - clears resume / bookmark position.  <br>
**Mezzmo Logs & Stats** - Opens the Mezzmo Kodi addon [logs & statistics](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Logs-&-Statistics) feature . <br>
**Mezzmo Search** - Launches the Mezzmo [search feature](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Searching-Your-Library) which allows searching of your Mezzmo content. <br>
**Mezzmo Addon GUI** - Launches the Mezzmo addon GUI for browsing your Mezzmo library how if is presented by Mezzmo and the rich Mezzmo features. <br>


All other Kodi context menu items remain and operate normally except for Mark as Watched/Unwatched (handled by Mezzmo mark watched) and Reset Resume Position (handled by Mezzmo Clear Bookmark). 


### Limitations

I've attempted to make as much Mezzmo functionality as possible available via the native Kodi interface but there are some limitations due to what Kodi supports and how some skins operate vs. browsing the Mezzmo library via the GUI mode.  This is why the Mezzmo Addon GUI quick launch feature exists.

**Here's a list of the current Kodi native mode limitations which are only available via the Mezzmo GUI mode:**

* Audio / music and picture playback (including slideshow viewing)
* Performance statistics
* Delayed bookmark sharing between 2 clients running Kodi native mode. Kodi native to Mezzmo GUI and Mezmo GUI to Kodi native are real time.
* Default view modes for Movies, TV Shows and others (Managed by the Kodi skin)
* Managing Kodi artwork caching (limited to time based)

[Other features](https://github.com/Conceiva/MezzmoKodiPlugin/wiki#mezzmo-addon-features) of the Mezzmo Kodi Addon, not listed above are available in native mode.  


<br>
<br>
