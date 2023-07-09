# Welcome to the Mezzmo Kodi Addon Wiki!  

## The easy and best way to experience Kodi and share your media libraries. 

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web browsers inside your home and outside your home. Install it onto your PC or laptops and start streaming all your files in minutes!  

With Mezzmo and Kodi together, Mezzmo is a centralized UPnP server which maintains your media libraries in one location but provides a powerful set of tools for metadata scraping, full customization of what each client sees, custom playlists with advanced query tools, full sharing of play counters, bookmarks (resume pointers) and similar with a full set of GUI based tools for easily maintaining your libraries.  Unlike many other UPnP solutions Mezzmo has full metadata support with Kodi.  This is one of many features which sets it apart from the others.  Additional features include full subtitle support, preferred audio stream settings, trailers, web based access, support for live streaming, integrated radio station addons, H.265/HEVC 4K support and more.  These features are all part of Mezzmo.  For additional information, [click here](http://www.conceiva.com/products/mezzmo/features.asp).

With the Mezzmo Kodi addon there is full integration into Kodi and [its skins](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Native-Kodi-Access), database and features.  The addon will automatically sync Kodi's database to Mezzmo in the background.  You no longer need to worry about messing with the Kodi database.  It's all taken care of for you.  If you need to build a new client or start over with an existing client, just install Kodi, then the Mezzmo addon and everything else is automatic.  Discovery of new media is automatic in Mezzmo with a full set of customization features for managing the metadata in your library.  
<br> 
***

### What's New ?

Updated July 9, 2023

The Mezzmo Kodi addon maintains a continuous development stream regularly deploying new fixes and features.  The release notes can be found [here.](https://github.com/Conceiva/MezzmoKodiPlugin/blob/Kodi-19%2B/README.txt).  The most recent releases have continued focusing on tightening the integration with Kodi for folks using the Mezzmo Kodi addon in [native mode](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Native-Kodi-Access) and adding full support for Kodi v20 Nexus.  

Additional Wiki updates were added which discuss how to [manage Kodi upgrades](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-upgrades) and [managing your storage](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-storage) with Mezzmo and the Mezzmo Kodi addon.  The managing storage updates include easily [adding capacity](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#adding-capacity) and [moving your library media](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#moving-media-locations) without rescraping your library or SQL tools. 

<br>

**Upcoming New Features**

**Kodi Mezzo addon v2.1.8.2 has been released to provide initial support for Initial testing for Kodi 21, Omega, development releases**

The [Proposed New Features](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Proposed-New-Features) page highlights current suggestions and ideas for upcoming Mezzmo Kodi addon enhancements.  

<br>

**Major New Features**

v1.1.9.1 / 2.1.9.1 added support for MediaMonkey UPnP servers and an option for dynamic music playlists for UPnP servers.  This feature will build an automatic music playlist when browsing UPnP music sources and add a context menu item to launch it for playback.  These versions also improve local trailer support information by allowing users to select the colors and more information for local YouTube, local IMDB and Internet YouTube trailers.  Now you can [easily distinguish](https://user-images.githubusercontent.com/63779136/249785704-9693acfd-9445-4585-ba7c-bbb82b6e1e69.jpg) which trailer you want to play and the source type. 

Versions 1.1.8.9 / 2.1.8.9 added another major new feature, [Mezzmo Fast Sync](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Native-Kodi-Access#mezzmo-fast-sync), which allows selecting a faster sync refresh interval between Mezzmo and Kodi.  You can now select 1-5 minutes.  This is primarily important when running the Mezzmo Kodi addon in native mode operation.  In GUI mode updates are instantaneous due to GUI mode reading directly from the Mezzmo database vs. native mode reads from the Kodi database.

Versions 1.1.8.7 / 2.1.8.7 added a major new feature, [Mezzmo Movie Previews](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews) to provide a theater like experience by playing a predefined set of movie trailers prior to the main feature.  The previews can be from the current year or the year the movie was released.  The main feature automatically starts after the previews, just like at the movies. 

Versions 1.1.8.3 / 2.1.8.3 [add the option](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) to sync Kodi director_link and writer_link tables to Mezzmo.  This will allow skins which have this feature to leverage director / writer searches in native mode operation.

Versions 1.1.8.0 / 2.1.8.0 add a [continuous loop](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views#kodi-picture-view) playback option to the automatic slideshow viewer for pictures.  Now you can select a single slideshow of your picture playlist or continuous playback until stopped.  This feature will support slideshows of up to 1,000 images.

[Mezzmo Keywords](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-keywords) feature is an additional context menu item, like Mezzmo Moviesets and Collections, which will provide a quick access listing of all Mezzmo keywords (Kodi tags) and when clicked with return a listing of library content that contains the selected keyword. Now you don't even need to create a Smart Playlist if you were using the keywords in Mezzmo just to filter on favorite content. Just add the keywords to your library content in Mezzmo and it is automatically available in Mezzmo Keywords.  This is an innovative, quick and easy way to access your favorite content.

[ Mezzmo Movie Collection](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) is a new feature which allows quick context menu access to all movies in a user defined movie collection. Other solutions either don't support movie collections (sometimes called versions) or require complicated file naming conventions, folder structures and similar. The Mezzmo Kodi Addon approach requires nothing complicated and is simply driven by Mezzmo keywords which contain the string ### in a keyword. Movie collections can be different versions, releases, formats or any other movie collection grouping you wish to define. They don't need to have anything in common other than the same keyword containing ###.  The Mezzmo music collection feature also supports music videos and the context menu will change to Mezzmo Music Video Collection when positioned on a music video. 

The Mezzmo Kodi addon has long supported moviesets automatically.  [Movieset Quick Access](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#movieset-quick-access) has been added to both GUI and Native modes to allow quick access to moviesets.  This feature searches your Mezzmo server and returns all of the movies in the set.

You can now [delete UPnP servers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Installation,-Updates-and-Support#managing-your-mezzmo-servers) which are not responding or no longer on your network from the server listing.  Previously a Refresh was required and rediscovering all servers on your network.

[Native Kodi Music Videos](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views#kodi-music-video-view) are now supported.  A Mezzmo Kodi [Addon setting](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) now allows selecting whether Mezzmo music videos are synchronized with Kodi as movies or music videos.  The default is movies and not all Kodi skins may support music videos but now you can choose how you would like music videos to be handled.


***
### Mezzmo addon features

- [Kodi 18](https://github.com/Conceiva/MezzmoKodiPlugin), [19, 20 and 21](https://github.com/Conceiva/MezzmoKodiPlugin/tree/Kodi-19+) versions with 100% feature parity and [seamless upgrades / downgrades](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-kodi-upgrades)
- Kodi clients **do not** need to be on the same version.  You can mix versions 18,19, 20 and 21.  
- Play and resume videos with 0-30 sec rewind / [lookback option](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers)
- Share [resume points](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#resume-point-sharing) / Watched statuses between other devices through the Mezzmo server
- Automatic backup of resume points every 30 seconds while media is playing
- Full [data exporting](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Data-Export) of Kodi video database tables and Mezzmo addon data
- Shows media in the sort order from the server
- More metadata than standard UPnP view with support for most [UPnP servers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/UPnP-Server-Support)
- Automatic Mezzmo and Kodi database synchronization using a background process with up to 5 [custom views](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Native-Kodi-Access#mezzmo-selective-sync)
- [Automatic discovery](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#automatic-discovery) of new library content with a powerful built-in metadata and artwork scraper
- Simplified [deletion](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#deleting-content) of Kodi library content
- Automatic detection of [duplicate](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library/#duplicate-library-content) library content
- Movie [trailer previews](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers) with up to 20 trailers and support for [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers)
- [Mezzmo Movie Previews](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews) to create a movie theater like experience from your movie library 
- Automatic support for [Movie Sets](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#movie-sets) with [Quick Access](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#movieset-quick-access) context menus
- Flexible user definable [movie collections](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) with quick context menu access
- Automatically stop paused playback [user selectable](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers) timer
- Performance [statistics](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Logs-&-Statistics) and log viewing
- [Option](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control) for managing Kodi artwork caching for Mezzmo
- Modify video [watched status](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#individual-item-context-menu-additions) in Mezzmo from the Kodi GUI
- [Automatically start](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#mezzmo-autostart) on your favorite playlist  
- Full metadata library [Search](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Searching-Your-Library) capability with adjustable prior search history
- Default [view modes](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view) for Movies, TV Shows and others
- [Native](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Native-Kodi-Access) Kodi and addon [GUI](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views) viewing modes 
- Play music with a [resume playback](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#music-item-context-menu-additions) capability (including audiobooks)
- View Photos manually or with the built-in [slideshow](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views#kodi-picture-view) viewer including continuous loop option
- Comprehensive [parental controls](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#parental-controls)
- [User selection](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) for syncing music videos as Kodi movies or [music videos](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views#kodi-music-video-view) 
- Automatic software updates
- Automatic Kodi database rebuild / restore

***

### Why Mezzmo ?

Kodi, with its huge addon community,  has a ton of functionality and there are a number of other popular media sharing solutions, so why Mezzmo and the Mezzmo Kodi addon ?<br>

While both statements are true they highlight the challenges today for many Kodi users.  Many users start out enjoying the capabilities of Kodi and sometimes other sharing solutions only to find themselves spending more and more time managing the complexities that have built up over time.  These complexities are often the many Kodi addons, metadata scraping challenges, software upgrade driven issues, media / file sharing challenges and limitations of various SMB, file structures and difficult XML file configurations, complex SQL / database setups and other complexities.  Other popular Kodi library sharing solutions often cause their own set of complexities or force their users to sacrifice certain functionality. Other UPnP/DLNA sharing solutions have multiple addons that you must choose from depending upon whether you want their interface or Kodi native.  With the Mezzmo Kodi addon you get both simultaneously in a single addon.   

The Mezzmo Kodi addon was designed to simplify the Kodi experience,  maximize the features available, give you your time back to enjoy watching your media and automate as much as possible.  Kodi is a great media client and a goal of the Mezzmo Kodi addon is to make it even better.  Many Mezzmo users often find themselves no longer spending nearly so much of their time maintaining Kodi, Kodi addons or their Kodi databases.  The challenges of dealing with Kodi's various scrapers, trying to rescrape or change individual metadata items and more can be very frustrating.  Kodi instances leveraging Mezzmo are typically far more stable as many of the administrative functions are moved to and managed by Mezzmo, leaving the Kodi clients to be more efficient and much less complex. In Kodi environments where multiple clients are involved the value is even greater since, with Mezzmo, you can [centrally manage](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-sharing) what your clients see and not spend time trying to manage each client.  The Mezzmo Kodi addon works with all Kodi skins and has some features which may help overcome limitations with some skins.   

Mezzmo will also grow with you as your needs increase.  Whether you want superior [library management](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library) tools, share your library across multiple Kodi and non-Kodi clients,  host all forms of media, add parental controls and more, Mezzmo has the solution for you.  See [here](http://www.conceiva.com/products/mezzmo/features.asp) for a complete set of Mezzmo features. 

If you are ready to fully enjoy Kodi the easy way, then Mezzmo is probably the solution for you.

***       

### Sample Mezzmo Kodi addon screenshots

![kodi_video](https://user-images.githubusercontent.com/63779136/164052020-94bbdc90-1851-4779-bb8a-169add154d4f.jpg)

![kodi_properties3](https://user-images.githubusercontent.com/63779136/164052112-80eed27b-b0b1-4990-8753-8c8ff754d8f2.jpg)

### Native Kodi Mode  
Click here to ([see more](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Native-Kodi-Access)).

![native_kodi1](https://user-images.githubusercontent.com/63779136/168551275-aebf5064-d2d5-4f07-b5de-5c36f1076f16.jpg)

***

### GUI Based Library Editor

Mezzmo provides a powerful GUI driven library editor which gives you full control and easier ways to update your library without writing SQL code or struggling through file naming standards, complicated metadata scrapers, complex path statements and similar.  [Click here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library) to see a better way to manage your library across all clients. <br> <br>

![mezzmo_properties_combined](https://user-images.githubusercontent.com/63779136/164066248-c48f89c3-665e-4991-b881-2ca6b22fb435.jpg)




<br>
<br>
<br>

