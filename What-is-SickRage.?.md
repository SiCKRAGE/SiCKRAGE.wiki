[ [What is SickRage.?] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/What-is-SickRage.%3F#what-is-sickrage) [ [How does this all work.?] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/What-is-SickRage.%3F#how-does-this-all-work) [ [Features] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/What-is-SickRage.%3F#features) [ [Screenshots] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/What-is-SickRage.%3F#screenshots) [ [Dependencies] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/What-is-SickRage.%3F#dependencies) [ [Forums] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/What-is-SickRage.%3F#forums) [[Bugs and Issues] ](https://github.com/SiCKRAGETV/sickrage-issues/wiki/What-is-SickRage.%3F#bugissues)  

## What is SickRage.?

SickRage is a program that downloads your favorite TV shows, then processes and stores them in your library.
And that all fully automated! Just set it up and as soon as there is a new episode released it gets downloaded. SickRage is your ultimate PVR.!  


## How does this all work.?
When you add a show to SickRage the data (like air-dates, episode name/number) are pulled from an indexer like [TheTVDb](http://thetvdb.com/) or [TvRage](http://www.tvrage.com/). At that point SickRage knows when a new episode is going to air and starts the search on your favorite Torrent and/or NZB site. For this search you can set [quality](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Quality-Settings) settings. For example: HDTV or SD quality. SickRage will go over all the results to find the [quality](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Quality-Settings) YOU want and when found snatches the torrent/nzb and sends it to your download client. (sabnzb, utorrent, transmission etc.) At this point SickRage start monitoring your clients download folder to see if the file is finished downloading. When this is the case SickRage starts the post-processing. Here you can tell SickRage to move the file to your shows folder, or also rename it, or send notifications to Plex/Kodi or to your smart-phone. The list is long for what you can do with post-processing, simply set the actions you prefer. 
And this whole proses is completely automated. So once you set it up no user intervention is required. 
This makes SickRage ideal for NAS devices. But can run on almost every other device.

## Features
 - Automatic subtitle downloads for your shows.
 - Build-in Torrent and NZB indexers.
 - Kodi/XBMC library updates, poster/banner/fanart downloads, and NFO/TBN generation
 - Configurable automatic episode renaming, sorting, and other post-processing
 - Easily see what episodes you're missing, are airing soon, and more
 - Automatic torrent/nzb searching, downloading, and processing at the qualities you want
 - Largest list of supported torrent and nzb providers, both public and private
 - Can notify Kodi, XBMC, Growl, Trakt, Twitter, and more when new episodes are available
 - Searches TheTVDB.com, TVRage.com, and AniDB.net for shows, seasons, episodes, and metadata
 - Episode status management allows for mass failing seasons/episodes to force retrying
 - DVD Order numbering for returning the results in DVD order instead of Air-By-Date order
 - Allows you to choose which indexer to have SickRage search its show info from when importing
 - SickRage can easily tell if info for an existing show comes from TheTVDB or TVRage when importing
 - Automatic XEM Scene Numbering/Naming for seasons/episodes
 - Available for any platform, uses a simple HTTP interface
 - Specials and multi-episode torrent/nzb support
 - Improved failed download handling
 - DupeKey/DupeScore for NZBGet 12+
 - Real SSL certificate validation
 - Supports Anime shows

## Screenshots
-[Desktop (Full-HD)](http://imgur.com/a/4fpBk)<br>
-[Mobile](http://imgur.com/a/WPyG6)

## Dependencies
 To run SickRage from source you will need Python 2.7.x, Cheetah 2.1.0+, and PyOpenSSL

## Forums
 Any questions or setup info your looking for can be found at out forums https://www.sickrage.tv

## Bug/Issues
[SickRage Issue Tracker](https://github.com/SiCKRAGETV/sickrage-issues)
