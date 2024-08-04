<br>Last updated August 3, 2024

Mezzmo and the Mezzmo Kodi addon have a rich set of tools to help you manage your Mezzmo artwork.  Like your media, metadata and similar Mezzmo manages artwork centrally and serves it to Kodi via the Mezzmo Kodi addon.  This combination means that you can easily manage your artwork in one location with a powerful set of tools and avoid some of the labor intensive and complexities of managing artwork natively within Kodi.  
 

### Basic Setup

The [Managing Your Library](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library) Wiki page introduces how to add content to your Mezzmo library, which is the first step.  Mezzmo has its own builtin scrapers to grab the initial artwork for video and music media.  Mezzmo has settings for managing the source of the scraping (i.e. from the scraper sites, from local artwork, scraping from files and similar.  These settings can be found in the [Metadata Retrieval Settings](http://www.mezzmo.com/wiki/doku.php?id=metadata_retrieval_settings) in Mezzmo.  I would recommend you start with the default settings until you get comfortable with the other options and your specific use cases.  The next thing to consider is the size of your artwork images.  These too are managed centrally in Mezzmo with the [Streaming Options](http://www.mezzmo.com/wiki/doku.php?id=options_streaming) settings.  I leave the default setting for backdrops and set the poster size to 360x360 but you can set it larger.  You can manage the artwork size for Kodi within its advanced settings tools and the texture cache is cleared every 30 minutes by the Mezzmo Kodi addon to ensure you get current updated artwork.  
  

### Artwork locations

Mezzmo stores and serves all artwork centrally.  This means no more fiddling with artwork on each Kodi device.  The Mezzmo Kodi addon will fetch the artwork from the Mezzmo server and insert it into Kodi as needed.  Mezzmo stores artwork in 3 central folders on the server based upon the Mezzmo database location under the [Mezzmo General Setings](http://www.mezzmo.com/wiki/doku.php?id=options_general) .  

| Artwork Folder        |                              Artwork types and description                             |
|-----------------------|----------------------------------------------------------------------------------------|
| \Artwork\Poster       | Poster and folder artwork managed by Mezzmo's scrapers and database                    |
| \Artwork\Backdrop     | Backdrop artwork managed by Mezzmo's scrapers and database                             |
| Artwork\UserPoster    | User and third party tool managed artwork.  See [UserPoster](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Artwork#userposter) and [Kodi Additional Artwork](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Artwork#kodi-additional-artwork) |
  

### UserPoster

Have you ever had actor / actress images which have been scraped from the Internet database sites where you just don't like the image which was retrieved ?  Or have you struggled to determine which actors / actresses in your library have images and which ones don't ?  If so, Mezzmo has a feature called UserPoster.  Essentially it provides the ability to override actor / actress images which have been scraped by Mezzmo.  In the Mezzmo database Artwork folder structure there are two folders called Poster and UserPoster.  Poster is managed by Mezzmo and UserPoster is where you can place images which will override Poster images.  So, for instance, if an actor image is found in UserPoster and an image for the same actor is found in Poster, Mezzmo will serve the UserPoster image to the clients. In this way you will always be certain which image the clients see even if it changes on the Internet or similar.  

I've written a [separate tool](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki) which will compare what is in Poster and UserPoster against the Mezzmo database so you can more easily manage your artwork.  It also allows you to continually download new actor / actress artwork without rescraping the media in your library. 
  

### Kodi Additional Artwork

Beginning with Mezzmo Kodi Addon version 2.2.0.7 a new setting was added called [Kodi Additional Artwork](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control).  This feature leverages the UserPoster feature to add support for [additional artwork types](https://kodi.wiki/view/Artwork_types) which Kodi supports.  The Kodi additional artwork feature currently just supports additional movie artwork.  If there is interest for other media types they can be added upon request. 

| Artwork Type          |              UserPoster Artwork Naming Standard                |
|-----------------------|----------------------------------------------------------------|
| banner                | movie-title-banner.jpg  (or .png)                              |
| clearart              | movie-title-clearart.png                                       |
| clearlogo             | movie-title-clearlogo.png                                      |
| discart               | movie-title-discart.png                                        |
| keyart                | movie-title-keyart.jpg                                         |
| landscape             | movie-title-landscape.jpg                                      |

When you update artwork in the UserPoster folder it immediately becomes available to all Kodi instances.  No other scraping or changes are needed. If the Kodi textures cache is causing the changes not to be seen immediately you can either wait for the 30 minute Kodi cache clear function of the Mezzmo Kodi Addon or you can clear it immediately via the [Mezzmo Context Menu](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#individual-item-context-menu-additions).   

Here is an example of the additional artwork for the movie "The Avengers"

![artwork2](https://github.com/user-attachments/assets/960d198c-8fee-4669-9ad6-5236e35544ab)

and here is how it looks within Kodi itself from the [CSV Export](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Data-Export) of artwork:

![artwork3](https://github.com/user-attachments/assets/596edb7f-a4aa-40c8-a509-813bfff70620)

The URL column indicates the various artwork filenames that Kodi and the Mezzmo server will be looking for in the UserPoster folder.  The artwork filename will be after the imagesearch= portion of the URL with the actual filename in the UserPoster folder having a dash (-) instead of a plus sign (+).  Otherwise they are identical.  The Mezzmo Kodi Addon handles inserting the additional artwork entries in the Kodi database automatically.  You don't need to do anything.  

Here's how it looks in Kodi:

![artwork4](https://github.com/user-attachments/assets/53fa3990-1aae-439a-858c-731475d3d563)
  

**Kodi Additional Artwork notes:**

* Most users are unlikely to use this feature so the default addon setting is disabled
* If you change the addon setting from disabled to enabled a full sync is required for the new URLs to sync to Kodi
* Mezzmo Kodi addon version 2.2.0.7 and Mezzmo version 6.0.7.25 and higher are required to leverage this feature
* If you are unclear on the exact name for a specific piece of artwork you can  do a [CSV Export](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Data-Export) of the Art table and see the naming in Kodi.
* Multiple fanart and backdrop images currently are not supported.  They can be added is there is enough demand.
* If you are running multiple Kodi clients off of Mezzmo with the Mezzmo Kodi Addon they don't need to be the same version of Kodi and you can mix / match the Kodi Additional Artwork setting.  This setting doesn't need to be the same on all clients. 
  

### Finding Missing Artwork

In addition to the [Mezzmo Artwork Checker](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki) tool to help you automatically manage and find new / missing actor / actress artwork, beginning with version 2.2.0.7 of the Mezzmo Kodi addon thee is a new feature which will log missing media artwork during the [https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync](sync process).  If artwork managed by Mezzmo that is in the poster and backdrop folders is missing and is supposed to sync to Kodi, the Mezzmo Kodi addon will log the missing artwork in the sync logs.


![artwork1](https://github.com/user-attachments/assets/5c3a3fd9-7dad-424e-ac1c-00f31396426c)

**Finding Missing Artwork Notes**

Finding Missing Artwork is limited to Movies, Music Videos and Episodes.  
You can match the Movie, Music Video and Episode numbers by exporting the corresponding table with the [CSV Export Tool](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Data-Export)
     



**Under construction** <br>



Add using poster, folder and poster artwork section <br>
Local artwork files <br>
Get metadata <br>
Maintenance <br>
Locking artwork <br>









