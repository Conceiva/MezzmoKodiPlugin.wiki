
## Mezzmo Overview

Updated May 17, 2022

Mezzmo is a powerful and flexible Windows based media server that lets you stream all your media to your devices and web browsers inside your home and [outside your](http://www.mezzmo.com/wiki/doku.php?id=streaming_outside_your_home) home. Install Mezzmo onto your PC or laptop and start streaming all your files in minutes! 

![mezzmosrv](https://user-images.githubusercontent.com/63779136/164159662-66ea2072-f152-4866-8d2d-ab9e027786d1.jpg)


<br>  

It provides a centralized easier and more secure way to manage all of your media.  Mezzmo can serve media content to Kodi and non-Kodi clients, including web clients via its internal web server.  Mezzmo supports many different [types of media](http://www.conceiva.com/products/mezzmo/formatsupport.asp) and provides full control of what each client sees. With Mezzmo you no longer have to manage complex SMB shares to all of your clients.  This is more simple and secure, since only Mezzmo will be accessing remote content on NAS or other SMB devices.  If all of your content is already on a server / PC / laptop with internal or USB attached storage then SMB mounts go away.  <br>

Media scraping, resume point management, trailers and many other common Kodi features that often require a list of addons, all can go away and be centrally managed by Mezzmo features.  The Mezzmo Kodi addon was designed to play nice with other Kodi addons and since Mezzmo doesn't leverage existing SMB mounts and similar you can test Mezzmo with the Mezzmo Kodi Addon in parallel with existing SMB mount or MySQL solutions to see the difference.  While the Mezzmo Kodi addon tracks its own data inside of the Kodi database, it cannot account for all other possible Kodi addons which may not play as nicely.  It is recommended that you backup your Kodi clients before deploying the Mezzmo Kodi Addon.  However, there have not been any recently reported issues with this. <br>

### Managing Sharing

Mezzmo provides a rich set of tools via its Media Devices function to control what clients see and can access within Mezzmo, including parental controls.  For a complete description of Media Devices sharing and options, please see the [Mezzmo website](http://www.mezzmo.com/wiki/doku.php?id=device_settings). 

![sharing3](https://user-images.githubusercontent.com/63779136/164051249-7945432f-0dec-4b71-af89-087cf2a985cd.jpg)


In this example Mezzmo has been configured just to serve 3 playlists to the specified Kodi client. 
<br>

![sharing1](https://user-images.githubusercontent.com/63779136/164051632-0b7cb07f-78af-4cba-af85-908915a4ed4b.jpg)


And here you see Kodi with the 3 playlists in the order specified.  This is just an example of the power of Mezzmo.  

![sharing2](https://user-images.githubusercontent.com/63779136/164051305-b9ccdfab-d638-43c0-8532-0359ba27fb06.jpg)


All metadata, artwork and media is sharable across all Kodi clients.  Mezzmo includes a builtin web server for local or remote / Internet based access to your media.  

### Resume Point Sharing
Resume points / bookmarks are also globally sharable.  By default they are local to each client. <br> 
To make your resume points / bookmarks global you need to edit the mezzmomediaserver.ini file. <br> 
It is typically located in:  /users/{user}/appdata/local/conceiva/mezzmo <br>

You will need to add the line "UseGlobalBookmarks=1"  in the DB section like the example below.  Then restart the Mezzmo server and your resume points / bookmarks will be shared across all of your clients, including [web users](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views#mezzmo-web-views). <br> 

[DB] <br> 
LoggingFolder=C:\Users\Video\AppData\Local\Conceiva\Logs <br> 
FileName=M:\Mezzmo\Mezzmo.db <br> 
UseGlobalBookmarks=1 <br> 
PluginsFolder=C:\ProgramData\Conceiva\Mezzmo\plugins <br> 



### Parental Controls

In addition to deciding what folders and playlists can be shared with any Mezzmo client, including Kodi, Mezzmo has a comprehensive set of parental controls.  These include by content rating, time of day, by device, system-wide and managing unrated material.  See [here](http://www.mezzmo.com/wiki/doku.php?id=parental_control) for a complete description.  Here is a screenshot of the parental controls in the Media Devices tab for managing parental controls on a specific device.

![parental1](https://user-images.githubusercontent.com/63779136/164915810-676da372-d7f8-4e4a-abb7-f83b1bef8c0f.jpg)



<br>
<br>







