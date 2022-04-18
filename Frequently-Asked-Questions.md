Mezzmo and Kodi together offer a powerful combination of capabilities to maximize your media viewing experience.  This FAQ page is focused on answering questions related to the Mezzmo Kodi Addon and Kodi integration with Mezzmo.  For Mezzmo specific questions or questions related to non-Kodi clients, please see the [Mezzmo FAQ](http://www.conceiva.com/products/mezzmo/faqs.asp) page. 


**This page is still under development with additional questions being added daily.  Please check back often.**

### Mezzmo Kodi Addon General Questions

**Q.** Are there any Kodi dependencies for the Mezzmo Kodi Addon ?  <br>
**A.** The only requirement is Kodi itself.  The addon is written in Python and adheres to the Kodi development standards.  No other addons, libraries or similar are required to run the addon.

**Q.** What systems will the Kodi Mezzmo Addon run on ? <br>
**A.** The addon runs on top of Kodi and should run on anything which runs standard versions of Kodi.  it's been extensively tested running with Kodi on Windows, Linux and Android operating systems.

**Q.** Does the Mezzmo Kodi Addon interfere or interact with any other Kodi addons ? <br>
**A.** By design the addon should not interfere with any other Kodi addons.  Some of its functionality can be used to replace a number of your current addons thereby reducing your Kodi complexity and overall maintenance.  As with any software installation, it is suggested that you backup your Kodi databases prior to installation.  The addon cannot account for every Kodi addon possibility, especially ones which write to the Kodi database.

**Q.** Why does the Mezzmo Kodi Addon write to the Kodi database ?  <br>
**A.** With the power of Mezzmo, the addon only writes what is necessary to the Kodi DB to offer enhanced functionality like actor / actress searches and such.  Most of what you see when running the addon comes straight from the Mezzmo server and not the Mezzmo data written to the Kodi databases.

**Q.** How does the Mezzmo Kodi Addon keep is data separate in the Kodi database ? <br>
**A.** The Kodi database has a table called a path.  In this table are specific unique entries created by for Mezzmo servers and content by the addon.  All other Mezzmo data in the Kodi database are linked back to these unique entries.  All otehr Kodi DB data is ignored by the addon.

**Q.** What is the overhead when running the Mezzmo Kodi addon ? <br>
**A.** The addon has been optimized to run as fast as possible under Kodi and minimize the overhead and resource requirements.  For example the background sync process runs in the background and disables real time checking / updates of Mezzmo media when sync is achieved.  The addon also maintains a separate database which tracks [overall performance](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Logs-&-Statistics) when browsing your Mezzmo library.  With this you can see the performance of your Kodi client working with Mezzmo.

**Q.** Does the Mezzmo Kodi interface create its own interfaces in Kodi ?  <br>
**A.** No, the Mezzmo Kodi addon is fully integrated into Kodi and looks like any other Kodi addon and content.  See [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Library-Views) to view sample screenshots of a Mezzmo library.

**Q.** Will the Mezzmo Kodi addon work with my current skin ? <br>
**A.** Yes, the Mezzmo Kodi addon has no skin requirements and is designed to play nice with all skins.  It has the ability to manage views centrally by content type which can greatly improve your viewing experience and simplify managing Kodi views.  See [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view) for more details.  

<br> <br> <br>

 
   



 

