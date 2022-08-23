Last updated August 23, 2022 

Beginning with versions 1.1.5.5 and 2.1.5.5 the Mezzmo Kodi addon offers significant improvements accessing Mezzmo video content via the native Kodi skin interface.  This is done via additional Kodi database updates for artwork and other metadata via the background sync process and adding many of the context menu options available via the normal Mezzmo GUI. Note that native mode is only available when accessing a Mezzmo server and not other uPNP servers.  This is due to native mode requiring Kodi database updates which are only available via the sync process with Mezzmo servers. [Other uPNP](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/uPNP-Server-Support) server content is accessible via the addon GUI mode. 

     
**Note that native mode is disabled by default.  When enabling native mode in the [addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) you will need to initially wait for the daily sync process to update the format of Mezzmo data written to the Kodi database.  You can speed up the process by clearing the Mezzmo data in the Kodi DB from the [addon settings.](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control)**

### Native View

From the normal Kodi skins you can play your favorite video content and will see the normal bookmark and playcount indicators, if enabled in the Mezmo Kodi [addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode). 

![native_kodi1](https://user-images.githubusercontent.com/63779136/168547595-22af87b9-9054-4d66-93ad-36a020c1d491.jpg)

### Context Menu

You can right click on your video items to see an additional set of Mezzmo functions available under the Mezzmo menu.  Use these instead of the normal Kodi context menu items (for watched flags and resume positions) to interact with your Mezzmo server content.  Beginning with Mezzmo Kodi addon version 2.1.6.4 and higher along with Kodi 20 (Nexus) or higher the context menu feature is enabled when the [Native Mode Sync Option](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) is enabled.  With Kodi 19 and lower the native mode context menu is always enabled.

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


**Here's a comparison of features available in GUI and Native mode:**


| Mezzmo Feature         |     GUI Mode     |     Native Mode    |
|------------------------|------------------|--------------------|
| Browse Mezzmo Library  |       Yes        | See note 1         |
| Mezzmo Music           |       Yes        |        No          |
| Mezzmo Pictures        |       Yes        |        No          |
| Log viewing            |       Yes        |       Yes          |
| Performance stats      |       Yes        |        No          |
| Metadata & artwork     |       Yes        |       Yes          |
| Mezzmo library search  |       Yes        |       Yes          |
| Set / Clear playcount  |       Yes        |       Yes          |
| Paused autopstop       |       Yes        |       Yes          |
| Movie Trailers         |       Yes        |       Yes          |
| Share resume points    |       Yes        | See note 2         |
| Parental Controls      |       Yes        |       Yes          |
| Kodi - Mezzmo DB sync  |       Yes        |       Yes          |
| Autostart playlist     |       Yes        |       N/A          |
| Smart playlists        |       Yes        | See note 1         |
| Active playlists       |       Yes        | See note 1         |
| Slideshow viewer       |       Yes        |        No          |
| Paused playback rewind |       Yes        |       Yes          |
| Auto software upgrades |       Yes        |       Yes          |
| Manage artwork caching |       Yes        | Time based only    |
| Default view modes     |       Yes        |       N/A          |
| CSV data export        |       Yes        |       Yes          |
| Non-uPNP servers       |       Yes        |        No          |
| Server autodiscovery   |       Yes        |       Yes          |


Note 1 - Mezzmo playlists (including Smart,m Active and others) can be added to Kodi favourites. <br>
Note 2 - In Kodi native mode bookmark sharing to Kodi clients is via the sync process and can be delayed.  GUI mode bookmark sharing is immediate since it reads directly from the Mezzmo server.




<br>
<br>
