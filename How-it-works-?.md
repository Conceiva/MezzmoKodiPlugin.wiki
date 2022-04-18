
## Mezzmo Overview

Mezzmo Windows is a powerful and flexible media server that lets you stream all your media to your devices and web browsers inside your home and outside your home. Install it onto your PC or laptops and start streaming all your files in minutes! 

<img src="https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/mezzmosrv.jpg" width="60%" height="60%"> <br>

<br>  

It provides a centralized way to manage all of your media and serve to Kodi and non-Kodi clients.  Mezzmo supports many different [types of media](http://www.conceiva.com/products/mezzmo/formatsupport.asp) and provides full control of what each client sees. <br>

In this example Mezzmo has been configured just to serve 3 playlists to the specified Kodi client. 

<br>

<img src="https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/sharing1.jpg" width="60%" height="60%"> <br>

And here you see Kodi with the 3 playlists in the order specified.  This is just an example of the power of Mezzmo.  
<br>

<img src="https://github.com/Conceiva/MezzmoKodiPlugin/blob/Wiki-images/sharing2.jpg" width="60%" height="60%"> <br>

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






