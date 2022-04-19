Mezzmo and Kodi together offer a powerful combination of capabilities to maximize your media viewing experience.  This FAQ page is focused on answering questions related to the Mezzmo Kodi Addon and Kodi integration with Mezzmo.  For Mezzmo specific questions or questions related to non-Kodi clients, please see the [Mezzmo FAQ](http://www.conceiva.com/products/mezzmo/faqs.asp) page. 


**This page is still under development with additional questions being added daily.  Please check back often.**  <br>
Last updated April 19, 2022

### Mezzmo Kodi Addon General Questions

**Q.** Are there any Kodi dependencies for the Mezzmo Kodi Addon ?  <br>
**A.** The only requirement is Kodi itself.  The addon is written in Python and adheres to the Kodi development standards.  No other addons, libraries or similar are required to run the addon.

**Q.** Will the Mezmo Kodi addon run on both Kodi 18 and Kodi 19 ? <br>
**A.** Yes.  There is two versions of the addon, supporting [Kodi 18](https://github.com/Conceiva/MezzmoKodiPlugin) and [Kodi 19](https://github.com/Conceiva/MezzmoKodiPlugin/tree/Kodi-19+).  They have feature parity.

**Q.** What about Kodi v20 (Nexus) ? <br>
**A.** The addon has not yet been tested with  Kodi 20 but I am unaware of any changes in Kodi 20 which would keep the [Kodi 19](https://github.com/Conceiva/MezzmoKodiPlugin/tree/Kodi-19+) version of the addon from working properly.  I will be testing the addon with Kodi 20 as development on Kodi 20 progresses further.

**Q.** What systems will the Kodi Mezzmo Addon run on ? <br>
**A.** The addon runs on top of Kodi and should run on anything which runs standard versions of Kodi.  it's been extensively tested running with Kodi on Windows, Linux and Android operating systems.

**Q.** Does the Mezzmo Kodi addon require Internet connectivity > <br>
**A.** It isn't required but is desired mainly for Mezzmo Kodi addon automatic updates (although these can done locally) and for playing trailers on the Internet.  Mezzmo needs Internet for metadata scraping but nothing else.  Artwork and such is served from the Mezzmo server and cached by Kodi. Artwork cache expiration with the Mezzmo Kodi addon can be immediate or every 30 minutes, depending upon the addon [settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control).

**Q.** Will Mezzmo and the Mezzmo Kodi addon support my large library ? <br>
**A.**  Mezzmo has been tested with up to 500,000 items in its database and over 500TB in media content.  The Mezzmo Kodi Addon has been tested up to 17,000 videos and over 70,000 actors / actresses being written to the Kodi DB.  The Mezzmo Kodi addon should be able to support any library up to the ability of Kodi to render the number of items via Python.  If you have specific questions, please reach out in the [support forums](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Installation,-Updates-and-Support#support).

**Q.** How many Kodi and non-Kodi clients can Mezmo stream concurrently ? <br>
**A.** There are no built-in limits but Mezzmo has been tested streaming 8 concurrent Blu-Ray quality full bitrate streams (over 350mbps) with no issues.  The only known limitation is the speed of the LAN interface on the Mezzmo server.

**Q.** Does the Mezzmo Kodi Addon interfere or interact with any other Kodi addons ? <br>
**A.** By design the addon should not interfere with any other Kodi addons.  Some of its functionality can be used to replace a number of your current addons thereby reducing your Kodi complexity and overall maintenance.  As with any software installation, it is suggested that you backup your Kodi databases prior to installation.  The addon cannot account for every Kodi addon possibility, especially ones which write to the Kodi database.

**Q.** Can I test Mezzmo and the Mezzmo Kodi Addon with my existing MySQL, MariaDB or similar installation ? <br>
**A.** Yes, and this is recommended if you are wanting to migrate so that you can see the side-by-side improvements.  All you need to do is install the Mezzmo server software, point it at your existing library files, let it import them into its library and then install the Mezzmo Kodi client.  You can [look here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-overview) to see a better overview of how it works and can run in parallel.  There will be a little time up front to build your library and likely play with its organization, now that you'll have a set of powerful tools to customize your layout but you'll free up a lot of time previously spent managing Kodi clients, metadata importing and many other issues often encountered with these other solutions.

**Q.** Will the Mezzmo Kodi addon work with more than one Mezzmo server ? <br>
**A.** There aare no inherent limits to the number of [uPNP servers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/uPNP-Server-Support) the Mezzmo Kodi addon will discover and can browse, including multiple Mezzmo servers.  However, it will only sync to one right now.  The sync server can be selected in the [settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers).  If you only have one Mezzmo server it is selected as the sync server automatically. 

**Q.** Why does the Mezzmo Kodi Addon write to the Kodi database ?  <br>
**A.** With the power of Mezzmo, the addon only writes what is necessary to the Kodi DB to offer enhanced functionality like actor / actress searches and such.  Most of what you see when running the addon comes straight from the Mezzmo server and not the Mezzmo data written to the Kodi databases.

**Q.** How does the Mezzmo Kodi Addon keep is data separate in the Kodi database ? <br>
**A.** The Kodi database has a table called path.  In this table are specific unique entries created by for Mezzmo servers and content by the addon.  All other Mezzmo data in the Kodi database are linked back to these unique entries.  All other Kodi DB data is ignored by the addon.

**Q.** Will the background sync process impact the performance of my Kodi client ? <br>
**A.** No.  The Mezzmo Kodi addon monitors the Kodi client.  Even though the background sync process has been tested while playing hit bitrate videos, if a file is playing it will skip the sync process for that interval.  You will be able to see this and the status of all background sync processing in the sync [log viewer](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Logs-&-Statistics). 

**Q.** What is the overhead when running the Mezzmo Kodi addon ? <br>
**A.** The addon has been optimized to run as fast as possible under Kodi and minimize the overhead and resource requirements.  For example the background sync process runs in the background and disables real time checking / updates of Mezzmo media when sync is achieved.  The addon also maintains a separate database which tracks [overall performance](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Logs-&-Statistics) when browsing your Mezzmo library.  With this you can see the performance of your Kodi client working with Mezzmo.

**Q.** What databases in Kodi does the Kodi Mezzmo Addon sync to  ? <br>
**A.** Currently just the Video database.  Most of the content seen when browsing a Mezzmo server playlist comes from the Mezzmo server and not Kodi itself, this includes artwork.  The video database sync is to support things like actor look-ups and similar functionality in Kodi. Syncing the music database has been tested a few times but due to Kodi's limited music support and the significant support for music in Mezzmo, there was no perceived value in syncing Mezzmo the Kodi music database.  This can be reexamined if there is enough demand.  Kodi doesn't have a picture database to sync.    

**Q.** My Kodi client is messed up how do I recover my Mezzmo views ? <br>
**A.** No problem.  This is another real powerful feature of the Mezzmo and Mezzmo Kodi Addon solution.  Simply rebuild or restore Kodi and then install the Mezzmo Kodi addon.  After that everything is automatic.  No need to do anything else.  Use this same process for new Kodi clients.  Simply install Kodi and install the Kodi Mezzmo addon then sit back and enjoy your free time.

**Q.** Does the Mezzmo Kodi addon create its own interfaces in Kodi ?  <br>
**A.** No, the Mezzmo Kodi addon is fully integrated into Kodi and looks like any other Kodi addon and content.  See [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views) to view sample screenshots of a Mezzmo library in Kodi.

**Q.** Will the Mezzmo Kodi addon work with my current skin ? <br>
**A.** Yes, the Mezzmo Kodi addon has no skin requirements and is designed to play nicely with all skins.  It has the ability to manage views centrally by content type which can greatly improve your viewing experience and simplify managing Kodi views.  See [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view) for more details.  

**Q.** Why isn't the Mezzmo Kodi Addon available via the Kodi repository ? <br>
**A.** The current Kodi Repository [standards](https://kodi.wiki/view/Add-on_rules) do not allow for submitting Python addons which leverage direct database access and suggests using JSON RPC calls.  This method of accessing the Kodi database is too slow, not extensive enough and would cause issues with the Mezzmo Kodi addon.  This issue has been acknowledged by Team Kodi.

**Q.** Where can I get the latest versions of the Mezzmo Kodi addon ? <br>
**A.** The latest versions of the addon can always be found on [GitHub](https://github.com/Conceiva/MezzmoKodiPlugin).

**Q.** If the Kodi Mezzmo Addon is not in the Kodi Repository, how do I get updates ? <br>
**A.** Starting with versions 1.1.4.4 and 2.1.4.4 the addon will do automatic updates against GitHub.  This is a standard third party repository feature in Kodi.  Note that automatic updates must be enabled in Kodi for this to work.  Otherwise you can download the latest versions from [GitHub](https://github.com/Conceiva/MezzmoKodiPlugin) .

**Q.** Are there plans to stop development on the Kodi 18 version of the Mezzmo Kodi addon ? <br>
**A.** Not at this time but this could change in the future if it became very difficult to maintain feature parity between the various versions of Kodi.

**Q.** A number of Kodi addons have seen development wane or stop.  Is the Mezzmo Kodi addon being actively developed ? <br>
**A.** Yes, the development activity has been continuous and was one of the primary reasons for adding the automatic update capability.  For a complete history of development activities please see the [readme.txt](https://github.com/Conceiva/MezzmoKodiPlugin/blob/master/README.txt) file

**Q.** How do I get help ? <br>
**A.** The Mezzmo Kodi addon has two support forums, one of Kodi and another on Mezzmo.  Please see [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Installation,-Updates-and-Support#support) for more details.


### Features and Functionality

**Q.** What kind of media content is supported by Mezzmo and the Mezzmo Kodi addon  <br>
**A.** Almost all kinds of video, audio and picture content is supported.  For a complete list see the Mezzmo website for [containers](http://www.mezzmo.com/wiki/doku.php?id=supported_container_formats) and media type support or contact Mezzmo [support](http://www.conceiva.com/support/default.asp) if you have questions.

**Q.** What about h265 and bitstream audio ? <br>
**A.** Both are fully supported, including at 4K at full UHD bitrates with no stuttering or often seen similar issues.  

**Q.** Will Mezzmo with the Mezzmo Kodi addon eliminate the stuttering issues I am seeing with my SMB mount solution ? <br>
**A.** Likely, yes.  SMB mount solutions require each client to grab chunks of the file via SMB from a file share and then process the video in Kodi. SMB wasn't designed to be a streaming protocol and these solutions often require very stable networks, more powerful clients or complex tuning.  With Mezzmo, Mezzmo will read the SMB mount once (vs. every client) and then will stream to the clients via HTTP.  This reduces the overhead on the clients and provides a smooth streaming experience.  Mezzmo adjusts its buffering based upon the speed of the network connection.  I've successfully tested full bitrate 4K HEVC video over 5ghz wireless to a Raspberry Pi 4 running LibreElec with no stuttering or buffering issues. 

**Q.** Will Mezzmo and the Mezzmo Kodi addon address my Kodi database errors and maintenance issues ? <br>
**A.** With Mezzmo and the Mezzmo Kodi addon your current Kodi data isn't needed and all Kodi database data is managed by the Mezzmo Kodi addon.  You no longer will need to do any Kodi database maintenance activities so you can delete your current Kodi database and let the Mezzmo Kodi addon manage it for you or you can keep it as is and just not perform Kodi DB maintenance.  Note with the later approach you will end up with duplicate entries in the database but the Mezzmo Kodi addon will ignore your prior data.  In either case I recommend doing a backup of your current Kodi database before installing the Mezzmo Kodi addon.     

**Q.** What about gapless audio ? <br>
**A.** Mezzmo lets you create music tracks and stream them with [gapless playback](http://www.mezzmo.com/wiki/doku.php?id=managing_music#gapless_music) to your devices. Simply select a set of music files and create a Gapless Multi-File. Mezzmo will stream them to your device without any gaps for seamless playback. MP3, FLAC, OGG and WAV audio formats supported.

**Q.** Can I still use my Kodi PVR ? <br>
**A.** Yes, you should be able to.  Please see the Mezzmo Kodi Addon with PVR Wiki [page](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-with-PVRs) for more specific details.

**Q.** Do I still need my Kodi trailer addon ? <br>
**A.** Trailer support is automatic with Mezzmo.  [Trailers](https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/trailers1.jpg) will be scraped with the other metadata by Mezzmo.  There is one limitation if videos have multiple trailers then only the first one will be presented in Kodi.  If there is enough demand to revisit this limitation, it could be added into Mezzmo and the Mezzmo Kodi addon.

**Q.** How do I manage resume points ? <br>
**A.** With Mezzmo and the Mezzmo Kodi addon, it is all automatic.  No more extra resume point addons should be required. While a file is playing the Mezzmo Kodi addon stores the resume point on the Mezzmo server every 30 seconds, just in case a Kodi client hangs, is rebooted etc.  In addition anytime a file is paused or stopped, the resume point is stored immediately.  When a file plays to the end the resume point is cleared.

**Q.** How do I share resume points across Kodi clients ? <br>
**A.** This is handled via a one time simple setting in your Mezzmo configuration.  Please see [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#resume-point-sharing) for more details.

**Q.** Does the resume point feature have a look-back / rewind feature ? <br>
**A.** Yes, this is a setting in the Mezzmo Kodi addon where you can rewind back up to 30 seconds prior to where you paused watching.  See [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers) for more details on the addon settings.

**Q.** Can I stop paused playback after a certain amount of time ? And activate the Kodi screen saver ? <br>
**A.** You can stop paused playback of video and music with the Mezzmo Kodi addon.  The Pause Autostop addon [setting](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers) allows adjustment from 0-60 minutes in 5 minute intervals.  Activation of the screensaver isn't currently supported but could be added upon request.  You can also use the more full featured Kodi [Autostop addon](https://github.com/xbmc/repo-scripts/tree/matrix/service.autostop) which is written from the  same code but has more features, including screensaver activation.  Note that the Autostop addon is only available for Kodi 19.  

**Q.** Does Mezzmo and the Mezzmo Kodi addon support external subtitles ? <br>
**A.** Yes.  Mezzmo has broad support for many different external subtitle [formats](http://www.conceiva.com/products/mezzmo/formatsupport.asp#SubtitleExternalRead).  Embedded and external subtitles are streamed to the Mezzmo Kodi addon and are fully playable by Kodi.  You can specify how subtitles are streamed via Mezzmo [settings](https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/mezzmo_properties3.jpg) for the media being streamed. 

**Q.** Why don't I see all of my non-Mezzmo uPNP server metadata when using the Mezzmo Kodi addon ? <br>
**A.** There are two possible reasons.  The first is that while the DLNA/uPNP standards exist, not all authors and manufacturers have implemented them the same. I've done my best to present as much information as available from the tested uPNP servers.  See [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/uPNP-Server-Support) for the tested list.  If you have questions on any of these please use the addon [support forums](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Installation,-Updates-and-Support#support) .  The second, more likely option, is that the uPNP server isn't making the metadata available.  Most uPNP servers offer a minimal amount of metadata and functionality.  This has given uPNP solutions a bad name.  This is where Mezzmo shines because it makes all metadata available across all media types across many different uPNP clients.  

**Q.** What about streaming radio station addons ? <br>
**A.** Like PVR addons, streaming radio addons should work fine with Mezzmo and the Mezzmo Kodi addon.  However, you might want to look at the radio station [plugins](http://www.mezzmo.com/wiki/doku.php?id=channels) available in Mezzmo.   Here's an [example](https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/radio1.jpg) of the iHeart radio channel being added to a Mezzmo library.  This channel provides access to all iHeart streaming radio stations with [categories](https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/radio2.jpg) for genre, geography etc.







<br> <br> <br>

 
   



 

