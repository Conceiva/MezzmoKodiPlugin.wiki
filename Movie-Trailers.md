Last updated May 6, 2022

Mezzmo locates movie trailers as part of its metadata scraping process.  The Mezzmo Kodi addon provides single trailers to the Kodi video information screen for playback.  In addition the Mezzmo Kodi addon adds support for displaying and playing up to 20 trailers per movie.  These additional trailers are gathered as part of the Mezzmo Kodi addon sync process.  Support for multiple trailers is enabled via the Mezzmo [Kodi addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view) options.  There are 3 options, 0, 10 and 20.  0 is disabled and the default is 10.  If the setting is 0 single movie trailers will still be available via the video information view.

### Single Movie Trailer

Clicking on the trailer button in the video information view will play the first trailer in the list in the [Mezzmo properties](https://user-images.githubusercontent.com/63779136/164109733-8d0429d2-07a7-4079-9fda-17ed60fdb888.jpg) window for the file.

![trailers2](https://user-images.githubusercontent.com/63779136/166738351-7f99aff3-a939-47cb-b0cf-41f188d3a272.jpg)

### Multiple Movie Trailers

When enabled in the Mezzmo [Kodi addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view) multiple movie trailers can be access via the context menu for any movie.  If the movie has a trailer the context menu will add a menu item called Mezzmo Play Trailers.


![item_context5](https://user-images.githubusercontent.com/63779136/166741264-018b3879-abfc-46ff-babb-2a370631717a.jpg)

When clicked, a listing of available trailers will be provided for playback.  If the trailer has already been watched it will be noted in blue.  Note that played tracking is reset each day during the daily sync process and is local to each Kodi client and not shared across clients like movies, TV shows and music files.

![item_context6](https://user-images.githubusercontent.com/63779136/167077997-20e4e587-4d23-4954-bc2d-d213791bd0c7.jpg)

Note that population of the trailer database is part of the background sync process.  When you first install the Mezzmo Kodi addon the trailer database will be empty but will populate as the sync process goes through your Mezzmo server database.  You can see the status in the Sync logs and playback of trailers is logged in the general logs.

![logs6](https://user-images.githubusercontent.com/63779136/166744990-32d4e087-4925-4b23-836c-c4b6cb1c79a9.jpg)


![logs7](https://user-images.githubusercontent.com/63779136/166745574-5071a23e-e16f-48ec-95bc-50f49582011d.jpg)


<br>
<br>

