--------------------
[ [The Manage menu] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#the-manage-menu) [ [Mass Update] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#mass-update) [ [Backlog overview] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#backlog-overview)  [ [Manage Searches] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#manage-searches)  [ [Episodes Status Management] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#episodes-status-management)  [ [Failed Downloads] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#failed-downloads)  [ [Missed Subtitle Management] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#missed-subtitle-management)  [ [Logs & Errors Menu] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#logs--errors-menu) [ [Settings (wrench and screwdriver)] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Remaining-settings-explained#settings--wrench-and-screwdriver)


--------------------


##News  

Here we try to keep you uptodate with the latest news.  

##IRC  

Here you can connect directly to the SickRage IRC channel. Jusft for some smalltalk of with a quick question.  

##Shows

* Gives you an overview of the shows you have added.  

`Select Column`  

 * `Next episode`  

 * `Prev episode`  

 * `Show`  

 * `Network`  

 * `Quality`  

 * `Downloads`  

 * `Active`  

 * `Status`  


`Layout`  

 * `Poster`  

 * `Small Poster`  

 * `Banner`  

 * `List`  

`Search:`  
Lets you search for an individual show name  

##Add Show

**Adding a new Show**
![add-show-1](https://cloud.githubusercontent.com/assets/7928052/9136713/18737ca6-3d19-11e5-9743-ea7e43d0eb50.png)

![add-show-2](https://cloud.githubusercontent.com/assets/7928052/9136715/1b4d7468-3d19-11e5-99ad-ee88c589bda6.png)

![add-show-4](https://cloud.githubusercontent.com/assets/7928052/9136719/1e5e100e-3d19-11e5-8eac-126249d1a446.png)

![add-show-5](https://cloud.githubusercontent.com/assets/7928052/9136720/20969526-3d19-11e5-9ec1-8b5f22226f82.png)


**Adding an existing show** 

![add-show-6](https://cloud.githubusercontent.com/assets/7928052/9136721/2269690a-3d19-11e5-9521-2e02c45c8126.png)

![add-show-8](https://cloud.githubusercontent.com/assets/7928052/9136723/248cf1f2-3d19-11e5-813e-5a765b4b43ab.png)



##Coming Episodes  

`Layout:`  
 * `Poster`  
Shows Coming Episodes as list with posters  
 * `Calendar`  
Shows Coming Episodes as calender with posters  
 * `Banner`  
Shows Coming Episodes as list with large Banners  
 * `List`  
Shows Coming Episodes as a basic list with no posters or banners    

`Sort By:`  

 * `Date`  
Allows you to sort the shows by Date  
 * `Network`  
Allows you to sort the shows by Network  
 * `Show`  
Allows you to sort the shows by Show name

`View Paused:`  
Allows you to hide or show paused shows in the overview  

##History  

`Clear history`  
Allows you to clear the history.  
`Trim History`  
Allows you to trim the history to just 30 days.  

`Limit:`  
Allows you to select how many events should be shown in History.  

`Layout:`  
 * `Detailed`  
The Detailed view shows you the most information of the entry's  
 * `Compact`  
The Compact view shows you the basic information of the entry's, main difference with Detailed is that plain names are removed and only icons are left  


##The Manage menu 

This Pull down menu gives you various Manage options to maintain your shows.

![manage](https://cloud.githubusercontent.com/assets/7928052/9113014/8187b6c0-3c52-11e5-8cd2-f2ec1800e6d9.png)

##Mass Update

* Mass Update is a very powerful tool that allows you to change settings of multiple shows at once. So no more need to go over every single show/episode and change the setting.  

![mass-update-1](https://cloud.githubusercontent.com/assets/7928052/9113032/98d9636e-3c52-11e5-854f-9deefe100a01.png)

The screens shows you an overview of your shows and what settings they use/have set. 
Here you can mainly start processes concerning your shows, like removing or starting a subtitle search. :  

`update`
Forces a full update of your shows data from the indexer. Replaces the old data in the database. Can be helpful in case you have problems with air dates, metadata etc.  
`rescan`  
Rescans all the files in your shows folder. Episodes,subtitles and metadata. etc.  
`Rename`  
Starts the Renaming proses to rename all the files as you have set under post-processing renaming.    
`search subtitle`  
Starts the subtitle search for your show.  
`Delete`  
Deletes the Show AND files. Dont confuse it with the Remove function.!  
`Remove`  
Removes the show from SickRage. Leaves all files and folders intact.  


![mass-update-2](https://cloud.githubusercontent.com/assets/7928052/9113037/a1adee10-3c52-11e5-8f2d-544e628ec495.png)

To modify the settings of the show itself you have to select the show(s) and push the edit button.  
Now you have the opportunity to set the following settings for all selected shows. :  

`Quality`  

`Archive on first match`  
Enable/disable Archive on first match for the shows.  
`Flatten Folders`  
Enable/disable Flatten Folders for the shows.  
`Paused`  
Enable/disable Paused for the shows.  
`Default episode status`  
Set the Default episode status for all selected shows  
`Scene numbering`  
Enable/disable Scene numbering for the shows.  
`Anime`  
Enable/disable Anime for the shows.  
`Sports`  
Enable/disable Sports for the shows.  
`Air by date`  
Enable/disable Air by date for the shows.  
`subtitles`  
Enable/disable subtitles for the shows.  

For more details on the functions them self see the [show settings explanation](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Show-settings-explained).

##Backlog overview  

* The Backlog Overview gives you a overview of what shows are wanted but not successfully downloaded by the Daily search. In case the episode has the color Yellow, SickRage will search that episode in a higher quality.    
![backlog-overview](https://cloud.githubusercontent.com/assets/7928052/9112947/47bfba6e-3c52-11e5-8027-0ab3980128fe.png)


##Manage Searches  

* This page will allow you to force a :  
  * Daily search  
  * Backlog search     
  * Find propers search   

![manage-searches](https://cloud.githubusercontent.com/assets/7928052/9113021/8ceda844-3c52-11e5-8fe0-8933672fe883.png)

##Episodes Status Management  

* Lets you change the Episode status of a certain type to another.  

![episode-overrview](https://cloud.githubusercontent.com/assets/7928052/9112962/56c10040-3c52-11e5-8939-c71a0c520e51.png)

First select the episodes that you want to change. For example you want to set all `skipped` episodes to `wanted`. When selected push on Manage.

![episode-overrview-2](https://cloud.githubusercontent.com/assets/7928052/9113729/886a297e-3c56-11e5-9df6-90da63e2977f.png)

Now you see an new screen witch is almost identical, You now you have to select the `skipped` shows/episodes and set the new status that you want. In our example that is `Wanted` so select `Wanted` and click on Go. Now all the `Skipped` shows that you had selected are set to wanted. 


##Failed Downloads  

* Allows you to see the Failed Downloads list. 

![failed-downloads](https://cloud.githubusercontent.com/assets/7928052/9112975/63370ee6-3c52-11e5-89c3-44fe97d8790a.png)

This pages shows you an overview of all the NZB/Torents that are marked as Failed. In case an NZB/Torrent was wrongly placed in the list you have the possibility to remove it. From time to time you get a bad NZB/Torrent. To prevent SickRage from downloading that same file again you have to add it to the Failed Download list. (failed.db) Otherwise you run the risk that SickRage picks the same file again. If you use NZBtoMedia (nzbtosickbeard for example) this is done automatically. With other methods this is not always the case. When that happens you can go to your show and select the episode and sett he episode status to failed. Or you can click on the search glass at the end of the episode line for a manual search. You will get a pop-up screen asking if SickRage should mark the episode as Failed.  


##Missed Subtitle Management  

* Lets you search for missing subtitles of your shows.  

![sub-1](https://cloud.githubusercontent.com/assets/7928052/9113066/ca197d92-3c52-11e5-8b10-9b1b74421118.png)

First you need to select the language that you want to search. You can select an individual language or all that you have set in the subtitle settings.  

![sub-2](https://cloud.githubusercontent.com/assets/7928052/9113088/d864421a-3c52-11e5-8521-2232094311e4.png)

Next you have to select the shows and/or episodes that you want the subtitles to be found for. Select go to start the process.  

##Logs & Errors Menu

* Allows you to see the log file and errors

![log](https://cloud.githubusercontent.com/assets/7928052/9112992/6f963af4-3c52-11e5-84f7-e6d5c27f925a.png)


**View logs (Errors)**  

![error](https://cloud.githubusercontent.com/assets/7928052/9134634/500aef36-3d06-11e5-9634-581a72ef33ea.png)  

In case SickRage encounters an error it will be shown on this page. Common errors are timeout errors like when a site is down. Or when you enter a wrong user-name/password. This page will be a great help in case you have an issue. The error will give you an indication where to search for the problem. From time to time you can encounter a "Bug" meaning an error is SickRage's code. Whit so many features, improvements and possible settings that can not be prevented. To make reporting an bug easy an button will appear called `Submit Errors`
When you push this button you will get an pop-up screen to ask if you want to submit the error to the SickRage Developers. The error will then be investigated. However before submitting make sure it is an actual error and if it is already reported or not. Also for this function to work you have to setup/add your GitHub account to the SickRage settings and have the debug log setting enabled.

`Clear Errors`  
Clears the errors from the page (Yellow Arrow)   

`Submit Errors`  
Lets you submit an error to the SickRage developers (Red Arrow)   


**View logs**  

![log](https://cloud.githubusercontent.com/assets/7928052/9123431/cff95448-3c8f-11e5-939f-7dee11c4a7cf.png)  

`Minimum logging level to display`  
* `DB`  
Shows all available log information?
* `Debug`  
Shows Debug/Info/Warning/Error log information?
* `Info`  
Shows Info/Warning/Error log information?
* `Warning`  
Shows Warning/Error log information?
* `Error`  
Shows only Error log information?

`Filter log by:`  
* `Backlog`  
Shows only the Backlog events  
* `Check Version`  
Shows only the Check Version events  
* `Daily Searcher`  
Shows only the Daily Searcher events  
* `Error`  
Shows only the Error events  
* `Event`  
Shows only the Event events  
* `Find Proper`  
Shows only the Find Proper events  
* `Find Subtitle`  
Shows only the Find Subtitle events  
* `Main`  
Shows only the Main events  
* `Post processor`  
Shows only the Post processor events  
* `Search Queue`  
Shows only the Search Queue events  
* `Show Queue`  
Shows only the Show Queue events  
* `Show Updated`  
Shows only the Show Updated events  
* `Tornado`  
Shows only the Tornado events  
* `Trakt Checker`  
Shows only the Trakt Checker events  
* `Trakt Rolling`  
Shows only the Trakt Rolling events  
* `Threat`  
Shows only the Threat events  

`Search log by:`  
Enter a specific search string  


## Options (wrench and screwdriver)

![settings-2](https://cloud.githubusercontent.com/assets/7928052/9113060/bd905cda-3c52-11e5-8224-79a32047b03b.png)

**Check for Updates**  

Lets SickRage check if there are any new updated and notify you.  

**Changelog**  
Shows the page with the Changelog. This lets you see the changes that where made to SickRage and what new functions where added.  

**Restart**  
Restarts ScikRage  

**Shutdown**  
Shuts down SickRage  

**Logout**  
Logs-out the current user  

**Server status**  

* Shows what processes are currently running or paused  

![server-status](https://cloud.githubusercontent.com/assets/7928052/9113801/cf57954c-3c56-11e5-9c4c-1de06ad91a13.png)


`Show Queue`  
Shows the list of queued show processes. When active you will see a list of shows that still need to get processed.  




