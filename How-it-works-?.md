
## Mezzmo Overview

Mezzmo Windows is a powerful and flexible media server that lets you stream all your media to your devices and web browsers inside your home and outside your home. Install it onto your PC or laptops and start streaming all your files in minutes! 

<img src="https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/mezzmosrv.jpg" width="70%" height="70%"> <br>

<br>  

It provides a centralized easier and more secure way to manage all of your media.  Mezzmo can serve media content to Kodi and non-Kodi clients, including web clients via its internal web server.  Mezzmo supports many different [types of media](http://www.conceiva.com/products/mezzmo/formatsupport.asp) and provides full control of what each client sees. With Mezzmo you no longer have to manage complex SMB shares to all of your clients.  This is more simple and secure, since only Mezzmo will be accessing remote content on NAS or other SMB devices.  If all of your content is already on a server / PC / laptop with internal or USB attached storage then SMB mounts go away.  <br>

Media scraping, resume point management, trailers and many other common Kodi features that often require a list of addons, all can go away and be centrally managed by Mezzmo features.  The Mezzmo Kodi addon was designed to play nice with other Kodi addons and since Mezzmo doesn't leverage existing SMB mounts and similar you can test Mezzmo with the Mezzmo Kodi Addon in parallel with existing SMB mount or MySQL solutions to see the difference.  While the Mezzmo Kodi addon tracks its own data inside of the Kodi database, it cannot account for all other possible Kodi addons which may not play as nicely.  It is recommended that you backup your Kodi clients before deploying the Mezzmo Kodi Addon.  However, there have not been any recently reported issues with this. <br>

### Managing Sharing

Mezzmo provides a rich set of tools via its Media Devices function to control what clients see and can access within Mezzmo, including parental controls.  For a complete description of Media Devices sharing and options, please see the [Mezzmo website](http://www.mezzmo.com/wiki/doku.php?id=device_settings). 

<img src="https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/sharing3.jpg" width="70%" height="70%"> <br> 

In this example Mezzmo has been configured just to serve 3 playlists to the specified Kodi client. 

<br>

<img src="https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/sharing1.jpg" width="70%" height="70%"> <br>

And here you see Kodi with the 3 playlists in the order specified.  This is just an example of the power of Mezzmo.  
<br>

<img src="https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/sharing2.jpg" width="70%" height="70%"> <br>

All metadata, artwork and media is sharable across all Kodi clients.  Mezzmo includes a builtin web server for local or remote / Internet based access to your media.  

### Resume Point Sharing
Resume points / bookmarks are also globally sharable.  By default they are local to each client. <br> 
To make your resume points / bookmarks global you need to edit the mezzmomediaserver.ini file. <br> 
It is typically located in:  /users/{user}/appdata/local/conceiva/mezzmo <br>

You will need to add the line "UseGlobalBookmarks=1"  in the DB section like the example below.  Then restart the Mezzmo server and your resume points / bookmarks will be shared across all of your clients, including web users. <br> 

[DB] <br> 
LoggingFolder=C:\Users\Video\AppData\Local\Conceiva\Logs <br> 
FileName=M:\Mezzmo\Mezzmo.db <br> 
UseGlobalBookmarks=1 <br> 
PluginsFolder=C:\ProgramData\Conceiva\Mezzmo\plugins <br> 

<br>
<br>






