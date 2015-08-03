Here you find more detailed information about SickRage's settings.

##General  

**Misc**  
`Default Indexer Language`  
With this setting you set the default language that needs to be used for your shows and metadata. Note: not for subtitles.!  
`Launch browser`  
Automatically opens the SickRage web page on startup.  
`Initial page`  
Select the default page that SickRage needs to open when you access the website.  
`When to update shows`  
You can manually set a time at witch SickRage updates/refreshes the shows information from the indexers.  9airdates etc.) Best to use a time at night when the device is idle.  
`Update shows on startup`  
Should SickRage update/refresh the shows information from the indexers on startup.? Enabling will slowdown the startup.! This option is mainly use-full if you use a device that is not running 24 hours a day. This than ensures you have the latest show data on startup.  
`Update shows on snatch`  
Lers SickRage update the shows data when an episode is snached.  
`Send to trash for actions`  
This option lets SickRage move the files to a recicle bin instead of the normal perminant delete. Note doesnt work on all Operating Systems.  
`Log file folder location`  
Lets you set a custom location for the log file. Also can be handy if you use a NAS to store the log on a usb stick. That allows the disks to go into standby and spin down.  
`Number of Log files saved`  
Lets you set he number of log files that are stored before deleted.  
`Size of Log files saved`  
Lets you set the size of the individual log files. Set the seize to your individual needs.  
`Use initial indexer set to`  
Lets you set the default indexer (thetvdb or tvrage) when adding a new show.  
`Timeout show indexer at`  
Lets you set a custom timeout value. Dont change unless asked or the indexer is very slow to respond to your request.  
`Show root directories`  
Shows an overview of your added root folder(s). Those are the folders where your shows are located.  
You can add, edit, delete and set a default folder.  

**Updates**  
`Check software updates`  
Lets SickRage check if there are new updates on startup, and at a specific time interval. It updates are available you will see a notification on top of your SickRage page. There you can update and check what changes where made.  
`Automatically update`  
Automatically approves updates and installs them.  
`Check the server every*`  
Lets you set the time interval for update checks. Once a day is advised to make sure you get the latest bug-fixes.  
`Notify on software update`  
Let SickRage sent a notification for the update to all notifiers that you have configured/enabled.  

**User Interface (Options for visual appearance.)**  
`Display theme`  
Currently there are 2 themes to chose from. The Dark and Light theme. Chose the theme of your preference.  
`Show all seasons`  
Allows you to collapse past/aired seasons on a shows page. This can be handy for shows that run for many years and you just need to see the recent season expanded.  
`Sort with "The", "A", "An"`  
When sorting the show list on name, you can chose to remove "The", "A", "An" from the name. Personal preference.  
`Filter Row`  
Lets you set a filter option on the show list. So you can filter shows.  
`Missed episodes range`  
Set the range in days of the missed episodes in the Coming Episode page  
`Display fuzzy dates`  
move absolute dates into tooltips and display e.g. "Last Thu", "On Tue"  
`Date style:`  
Lets you chose the Date style for how a date should be shown.  yyyy-mm-dd thusday-mm-yy etc.  
`Time style:`  
Use AM/PM time or 24hr.  
`Timezone:`  
Lets you set the timezone. Display dates and times in either your timezone or the shows network timezone  
`Download url`  
[See here](https://github.com/SiCKRAGETV/sickrage-issues/wiki/How-to-use-Download-url)  


**Web Interface**  
`API key`  
The API key is used by external apps like download clients to communicate with SickRage. Generate a key and add it to your preferred app.  
`HTTP logs`  
This enables logs from the internal Tornado web server. Let this be disabled unless ask to enable.  
`HTTP username`  
You can set a username and pasword when opening the SickRage website.  
`HTTP password`  
You can set a username and pasword when opening the SickRage website.  
`HTTP port`  
The port on witch SickRage accepts http connections. Make sure no other application uses this port.!  
`Listen on IPv6`  
Enable ipv6 support and attempt binding to any available IPv6 address.  
`Enable HTTPS`  
lets you enable HTTPS for secure connections.  
`HTTPS certificate`  
file name or path to HTTPS certificate  
`HTTPS key`  
file name or path to HTTPS key  
`Reverse proxy headers`  
?  
**Advanced Settings**  
`CPU throttling:`  
Lets you control the CPU usage. Can be handy on low powered devices.Note : High is lower and Low is higher CPU use.  
`Anonymous redirect`  
Lets you set backlink protection via anonymizer service when opening a link.  
`Enable debug`  
Lets you enable debug logs. This give you more log information than normal.is A requirement for troubleshooting if you encounter an error/bug.  
`Verify SSL Certs`  
This feature enables the verification of SSL certificates for HTTPS etc.. This should only be disabled in case of SSL errors or for testing. But first check if you have installed pyton correctly with pyopenssl and cryptology.  
`No Restart`  
Only shutdown when restarting SR. Only select this when you have external software restarting SR automatically when it stops (like FireDaemon)  
`Encrypt passwords`  
Lets you encrypt passwords in your config.ini file. Make sure the password only contains ASCII characters.  
`Unprotected calendar`  
By default the calendar is protected. This options disables the protection so that an third party app can access it. (like Google Calendar)  
`Proxy host`  
Let you set a Proxy to use with SickRage.  
`Default deleted episode status:`  
Lets you set the default status of shows that have been deleted or have already been aired and not found in the folder.  

**GitHub**  
`Branch version:`  
This shows the Sickrage versions you can select. Master branch is the default and the Develop branch is hidden, and can only be access if a GitHub account is added. However end-users should always use Master and only switch to Develop if asked.  
`GitHub username`  
Here you can add your GitHub username.  
`GitHub password`  
Here you can add your GitHub password.  
`GitHub remote for branch`  
default:origin. Access repo configured remotes (save then refresh browser)  
`Git executable path`  
only needed if OS is unable to locate git from env  
`Git reset`  
Removes untracked files and performs a hard reset on git branch automatically to help resolve update and missing files issues.  

##Search Settings  

**Episode Search**  
`Randomize Providers`  
`Download propers`  
`Check propers every:`  
`Backlog search frequency`  
`Daily search frequency`  
`Usenet retention`  
`Ignore words`  
`Require words`  
`Allow high priority`  
`Daily search on startup`  
`Run backlog on startup`  
`Use Failed Downloads`  
`Delete Failed`  

**NZB Search**  
`Search NZBs`  
`Send .nzb files to:`  
`SABnzbd server URL`  
`SABnzbd username`  
`SABnzbd password`  
`SABnzbd API key`  
`Use SABnzbd category`  
`Use SABnzbd category for anime`  
`Use forced priority`  

**Torrent Search**  
`Search torrents`  

##Search Providers  

`Provider Priorities`  
**Provider Options**  
Configure provider:  
`URL:`  
`API key:`  
`Enable daily searches`  
`Enable backlog searches`  
`Season search fallback`  
`Season search mode`  

**Configure Custom Newznab Providers**  
`Select provider:`  
`Provider name:`  
`Site URL:`  
`API key:`  
`Newznab search categories:`  

##Subtitles Search  
`Search Subtitles`  
`Subtitle Languages`  
`Subtitle Directory`  
`Subtitle Find Frequency`  
`Subtitles History`  
`Subtitles Multi-Language`  
`Embedded Subtitles`  
`Extra Scripts`  
**Subtitle Plugins**  

##Post Processing  
`TV Download Dir`  
`Process Episode Method:`  
`Delete RAR contents`  
`Skip Remove Detection`  
`Extra Scripts`  
`Move Associated Files`  
`Sync File Extensions`  
`Postpone post processing`  
`Rename .nfo file`  
`Rename Episodes`  
`Change File Date`  
`Scan and Process`  
`Don't delete empty folders `  
`Auto Post-Processing Frequency`  
`Unpack`  
`Use Failed Downloads`  
`Delete Failed`  

**Episode Naming**  
`Name Pattern:`  
`Multi-Episode Style:`  
`Strip Show Year`  
`Custom Air-By-Date`  
`Custom Sports`  
`Custom Anime`  
**Metadata**  

  

SickRage lets you set the individual settings for a show. Below you will find an explanation on how those settings work.   



##Buttons Info navigation and settings  
(Reference the numbers to the picture below.)  

1 `Edit`  
Opens the edit section of the show. Here you can specify your settings for this show.  
2 `Pause`  
This will Pause/Resume your show. If paused no newly aired episodes will be downloaded.  
3 `Remove`  
Lets you remove the show from SickRage. When pushed you will get an pop-up screen with the question to remove the show with or without he file/folder.  
4 `Re-Scan`  
Rescans all the files in your shows folder. Episodes,subtitles and metadata. etc.  
5 `Force-Full Update`  
Forces a full update of your shows data from the indexer. Replaces the old data in the database. Can be helpful in case you have problems with air dates, metadata etc.  
6 `Preview Rename`  
Opens the Preview Rename page. It allows you to see how the files will look like after the rename, if you have setup renaming in post-processing.  
7 `Download Subtitles`  
Starts an automatic search for missing subtitles for the show.  
8 `Change Show:`  
This settling lets you quickly navigate between shows without returning to the main page.  
9 `Display Specials`  
Lets you hide specials from the page.  
9 `Seasons`  
Lets you quick jump to the selected season.  
10 `Summery`  
Summery of the show. This includes  : Name,IMDB score, production country/year, links to indexer/IMDB/XEM, genre, Quality, airtime, Show Status, default EP Status, file path, Scene Name, Size.  
11 `Setting overview`  
Gives a quick overview of the most important settings that are in use for the show.  
12 `Change selected episodes to:`  
Lets you set individual episodes to your preferred status.  
13 `Status check-boxes`  
Lets you select what episodes should be showed with what status.   
14 `select columns` 
This lets you customize the columns of the seasons. You can add the seize columns or the filename columns etc.  The columns that can be set are:   
`NFO`             Shows if a *.nfo is present for the episode in the folder.  
`TBN`  
`Episode`         Shows the episode number supplied by the indexer.  
`Absolute`        Shows the Absolute supplied by the indexer.  
`Scene`           Adds a field to manually enter a scene number.  
`Scene Absolute`  Adds a field to manually enter a scene absolute number.  
`Name`            Shows the episode name supplied by the indexer.  
`File name`       Shows the file name of the episode.  
`Seize`           Shows the seize of the episode file.  
`Airdate`         Shows the airdate of the episode.  
`Download`  
`Subtitles`       Shows the subtitles that are downloaded with a small flag.  
`Status`          Shows the status of the episode. (wanted,skipped, downloaded HDTV etc.)  
`Search`          By clicking on the search glass you can manually search for an episode.  

![show-overview](https://cloud.githubusercontent.com/assets/7928052/9025754/b545359c-3913-11e5-930f-1a4ccae21030.png)


##Edit Button  

(Reference the numbers to the picture below.)  

1  `Location:`  
Lets you set the location of the shows folder.  
2  `Scene Exception:`  
Lets you set and remove Scene Exceptions. See [Scene exceptions and numbering](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Scene-exceptions-and-numbering) for more info.  
3  `Quality:`  
Lets you set the quality of the file that SickRage should download. See [Quality Settings](https://github.com/SiCKRAGETV/SickRage/wiki/Quality%20Settings) for more info.  
4  `Default Episode Status:`  
Lets you set the Default Episode Status. Needs to be set to WANTED if you want new shows to be downloaded.! See [Default Episode Status](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Default-Show-Status) for more info.  
5  `Info Language:`  
Lets you set the default language for the show. Info, descriptions etc. Note, not subtitles.!  
6  `Flatten files (no folders):`  
7  `Paused:`  Lets you pause the show. Prevents shows from being downloaded.  
8  `Subtitles:`  Enable or disable the automatic download of subtitles for this show.  
9  `Scene Numbering:`  Enable or disable Scene Numbering. See [Scene Numbering](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Scene-exceptions-and-numbering#what-is-scene-numbering) for more info.  
10 `Air by date:`  Select if the shows contains the airdate instead of the normal S01E01 format in the title.   
11 `Sports:`  ?  
12 `Anime:`  Select if the show only contains an episode number instead of the normal S01E01 format in the title.  
13 `DVD Order:`  ?  
14 `Archive on first match:`  check this to have the episode archived after the first best match is found from your archive quality list.  
15 `Ignored Words:`  All releases containing those words will be skipped.! Use with caution.!  Separate words with a comma, e.g. "word1,word2,word3"  
16 `Required Words:`  All releases NOT containing those words will be skipped.! Use with caution.! Separate words with a comma, e.g. "word1,word2,word3"  

![show-edit](https://cloud.githubusercontent.com/assets/7928052/9025903/0968f136-3919-11e5-97ed-a064e493bd02.png)



##Mass Update

Mass Update allows you to change settings of multiple shows at once.






