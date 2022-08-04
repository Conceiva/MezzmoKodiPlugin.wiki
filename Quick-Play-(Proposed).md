Last updated August 4, 2022

### Quick Play Proposal Overview

The concept of Quick Play is similar to other addons like Super Favorites and similar where you can play your most favorite videos (movies, TV episodes, home videos etc..) by opening the context menu from anywhere without the need for managing yet another addon.  It would be built into the Mezzmo Kodi addon as another feature.  I am initially thinking it would be driven by Mezzmo keywords (aka tags for Kodi) but with a special naming and via the Mezzmo Kodi Sync process it would sync to all Kodi clients.  The feature could be enabled or disabled via the [addon settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode).  No manual syncing / copying of data for each Kodi client like with other solutions. A stretch option would be, in addition to the centrally driven Mezzmo keyword lists, to allow clients to also manage their own local Quick Play lists but they would be local to a client.  I am less inclined for this since it breaks the overall simplicity of the feature.

Here's an example of how the Quick Play feature might look like with a few movies where I added the keywords "QPLAY My Favs 1 and QPLAY My Favs 2" in the Mezzmo library:

When you open the context menu the Mezzmo menu item is there as it is already.

![qplay1](https://user-images.githubusercontent.com/63779136/182798627-84034325-4d77-4465-95d6-10dc052656cf.jpg)


Next in the context menu you will see a new menu item called Mezzmo Quick Play.  It could be anywhere in the menu.  In this case I just put it at the bottom for this quick mock up.  

![qplay2](https://user-images.githubusercontent.com/63779136/182799713-535282a5-9d00-41aa-b34a-a2d44457ea99.jpg)


Clicking on the Mezzmo quick Play menu item will provide a listing of different Quick Play groups, in this case My Favs 1 and My Favs 2.  The Mezzmo Kodi addon would strip QPLAY from name.  QPLAY or similar is needed to differentiate Quick Play tags from normal movie tags which get added to Kodi's tags.  Otherwise all tags would show up as a Quick Play group.  With Quick Play we are only wanting your favorites.

![qplay3](https://user-images.githubusercontent.com/63779136/182800360-51f4c93a-c938-4ab4-8129-5749fd74c23a.jpg)


Lastly, when you click on a group you will see all the movies you have tagged as Quick Play (i.e. your favorites0.  There are two possible options at this point, a simple list or a standard Kodi video listing with all the metadata.  The simple list is much easier to code vs. the full Kodi listing and I am wondering since these are your most favorite movies, is all of the metadata really necessary.  I am open to suggestions here but I am thinking most people know there favorites pretty well already.

**Simple list option**

![qplay4](https://user-images.githubusercontent.com/63779136/182801103-6a1590a4-95b3-456b-b537-426c98268684.jpg)



**Full Kodi List option**


![qplay5](https://user-images.githubusercontent.com/63779136/182801114-89075d94-bd00-4db7-9038-38b860b3dddd.jpg)



<br>
<br>
<br>
