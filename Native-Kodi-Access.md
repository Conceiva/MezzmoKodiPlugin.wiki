Last updated April 30, 2023 

Beginning with versions 1.1.5.5 and 2.1.5.5 the Mezzmo Kodi addon offers significant improvements accessing Mezzmo video content via the native Kodi skin interface.  This is done via additional Kodi database updates for artwork and other metadata via the background sync process and adding many of the context menu options available via the normal Mezzmo GUI. Note that native mode is only available when accessing a Mezzmo server and not other uPNP servers.  This is due to native mode requiring Kodi database updates which are only available via the sync process with Mezzmo servers. [Other uPNP](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/uPNP-Server-Support) server content is accessible via the addon GUI mode. 

     
**Note that native mode is disabled by default.  When enabling native mode in the [addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) you will need to initially wait for the daily sync process to update the format of Mezzmo data written to the Kodi database.  You can speed up the process by clearing the Mezzmo data in the Kodi DB from the [addon settings.](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control)**

### Native View

From the normal Kodi skins you can play your favorite video content and will see the normal bookmark and playcount indicators, if enabled in the Mezmmo Kodi [addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode). 

![native_kodi1](https://user-images.githubusercontent.com/63779136/168547595-22af87b9-9054-4d66-93ad-36a020c1d491.jpg)

### Context Menu

You can right click on your video items to see an additional set of Mezzmo functions available under the Mezzmo menu.  Use these instead of the normal Kodi context menu items (for watched flags and resume positions) to interact with your Mezzmo server content.  Beginning with Mezzmo Kodi addon version 2.1.6.4 and higher along with Kodi 20 (Nexus) or higher the context menu feature is enabled when the [Native Mode Sync Option](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) is enabled.  With Kodi 19 and lower the native mode context menu is always enabled.

![native_kodi2](https://user-images.githubusercontent.com/63779136/168548935-bc3acdeb-7476-4ac1-b386-057b47a3ab2d.jpg)

![native_kodi6](https://user-images.githubusercontent.com/63779136/216816160-c4c07acc-730e-4aff-a2cc-d1f5de15c2d0.jpg)



**Mezzmo Mark Watched** - Sets Mezzmo and Kodi play counters to 1 for the selected item.  <br>
**Mezzmo Mark Unwatched**  -   Sets Mezzmo and Kodi play counters to 0 and clears the last played time and bookmark / resume position for the selected item.   <br>
**Mezzmo Movie Trailers**  - Selects which [movie trailer](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers) to view, if enabled in the Mezzmo Kodi [Addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view). <br> 
**Mezzmo Movie Set** - If the selected item is a member of a movieset this will access the [Movieset Quick Access](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#movieset-quick-access) feature <br>
**Mezzmo Movie Collection** - If the selected item is a member of a collection this will access the [Mezzmo Movie Collection](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) feature <br>
**Mezzmo Keywords** - Allows quick access to library [content with keywords](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-keywords) without the need for smart playlists <br> 
**Mezzmo Clear Bookmark** - clears resume / bookmark position.  <br>
**Mezzmo Logs & Stats** - Opens the Mezzmo Kodi addon [logs & statistics](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Logs-&-Statistics) feature . <br>
**Mezzmo Search** - Launches the Mezzmo [search feature](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Searching-Your-Library) which allows searching of your Mezzmo content. <br>
**Mezzmo Addon GUI** - Launches the Mezzmo addon GUI for browsing your Mezzmo library how it is presented by Mezzmo and the rich Mezzmo features. <br>


All other Kodi context menu items remain and operate normally except for Mark as Watched/Unwatched (handled by Mezzmo mark watched) and Reset Resume Position (handled by Mezzmo Clear Bookmark). 

### Mezzmo Selective Sync

The Mezzmo Kodi addon offers selective synchronization of your Mezzmo library with Kodi.  This capability allows you do define up to 4 additional totally customizable views of your Mezzmo library, in addition to the default entire video library.  Example uses here could be different library content for one Kodi client vs. another or running multiple profiles on a single Kodi device where each profile has different Mezzmo library content in its Kodi database, all being centrally managed.

Here's how it works.  First, in Mezzmo, you create a [smart playlist](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#smart-playlists) for each unique sync profile you need with a special name tag that the [Mezzmo Kodi Addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) would tie to your Kodi profile and/or device.  There are a couple of specific items that need to be in the smart playlist, specifically be located at the video level in your Mezzmo library (Library\Video), have a tag in the name of ###1, ###2, ###3 or ###4, and be sorted by most recently added.  Everything else could leverage the full power of the Mezzmo [smart playlists](http://www.mezzmo.com/wiki/doku.php?id=using_smart_playlists) to customize the smart playlist.  You can create up to 4 of these smart playlists with each being different, however you'd like.   

The Mezzmo Kodi addon will not display these special playlists when you browse your Mezzmo library in GUI mode but they will be visible in the Mezzmo management console where you have full flexibility on changing their content.  

In this example I chose to sync two folders with the smart playlist name of "Shared Folders ###1".  The Shared Folders part of the name is irrelevant and can be anything you want.  The ###1 is the important part.  I chose to share a couple of library folders with the Smart Playlist criteria.

![proposal7](https://user-images.githubusercontent.com/63779136/190845421-82093270-5b1f-4ace-b726-9fd0b165bfb1.jpg)

The second step is to select the associated tag in the Mezzmo Kodi addon native mode settings.  The Mezzmo selective sync tag setting has 5 options: All, ###1,  ###2, ###3 and ###4 which align to special tags in the smart playlists with the default setting being All.  If you want to change what is shared via the sync process you simply update the smart playlist criteria on Mezzmo which is either then picked up automatically by the hourly / daily sync process on each Kodi instance or you can force an immediate resync between Kodi and Mezzmo in the recently [added feature](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Proposed-New-Features#immediate-full-sync) Immediate Full Sync.  

The Mezzmo Selective Sync Tag setting is only be visible if Kodi Native Mode Sync is enabled, which controls the overall Mezzmo - Kodi sync process. When using the Mezzmo selective sync capability the Mezzmo Kodi addon checks to ensure the selected playlist tag (i.e. ###1,  ###2, ###3 and ###4) is found.  If it is not, it defaults to All, synchronizing your entire Mezzmo library.  The [sync logs](https://user-images.githubusercontent.com/63779136/191346202-86b52845-cbc4-4a02-8b0e-1d220085432b.jpg) will indicate whether a full sync or a selective sync occurs.  
      
![proposal8](https://user-images.githubusercontent.com/63779136/190846049-008d3408-bf7c-49ac-b4d2-9d1469e77d9e.jpg)


### Limitations

I've attempted to make as much Mezzmo functionality as possible available via the native Kodi interface but there are some limitations due to what Kodi supports and how some skins operate vs. browsing the Mezzmo library via the GUI mode.  This is why the Mezzmo Addon GUI [quick launch](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Native-Kodi-Access#context-menu) feature exists.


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
| Mezzmo Movie Previews  |       Yes        |       Yes          |
| Movieset Quick View    |       Yes        |       Yes          |
| Mezzmo Movie Collection|       Yes        |       Yes          |
| Share resume points    |       Yes        | See note 2         |
| Parental Controls      |       Yes        |       Yes          |
| Kodi - Mezzmo DB sync  |       Yes        |       Yes          |
| Mezzmo selective sync  |       N/A        |       Yes          |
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


Note 1 - Mezzmo playlists (including Smart, Active and others) can be added to Kodi favourites. <br>
Note 2 - In Kodi native mode bookmark sharing to Kodi clients is via the sync process and can be delayed.  GUI mode bookmark sharing is immediate since it reads directly from the Mezzmo server.




<br>
<br>
