## What is NZBtoMedia.?

NZBtoMedia is a collection of scripts for [post-processing](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Post-Processing).
Normally SickRage scans the download folder for new files/downloads every 10 minutes. However that prevents the hard disks from going into sleep/hibernation. Scripts on the other hand let SickRage instantly know if a download was completed. There fore the scanning of the `tv download folder` isn't necessary anymore. (and the hard disk can go into sleep/hibernation.)
Another advantage is that other [post-processing](https://github.com/SiCKRAGETV/sickrage-issues/wiki/Post-Processing) options can be done, before the file is sent to Sickrage. (media check, renaming etc.)
But most of those options are already included in SickRage, so you probbebly wont use them in the scripts.
Last probbebly the MOST important reason, it supports automated failed downloads. Meaning that when you client fails to download the file a notification gets sent to SickRage and a new search gets started, with hopefully now a valid file.


## With what client i can use NZBtoMedia.?

With every client that allows to run a script after the download. Most famous is probbebly SABnzb, but also Synology's Download Station and Transmission support this.
For more info see [NZBtoMedia's Repo](https://github.com/clinton-hall/nzbToMedia/wiki#downloaders)

## How do i setup nzbtosickbeard with SabNZB.?

You might already be familiar with the SABtoSickbeard script if you used SabNZB. However SABtoSickbeard is outdated and doesn't support automated failed downloads. nzbtosickbeard on the other hand does. 
The setup is almost identical to the way you are used to setup SABtoSickbeard. First you need to configure the autoProcessMedia.cfg to include your user-name/passwords/ip/port etc. See hire how to do this.

==

**Lets get started**

![2](https://cloud.githubusercontent.com/assets/7928052/9875009/02a04048-5bab-11e5-9f25-a14f4fa42566.png)

First step is to let SABnzb know where the NZBtoMedia scripts are located. 
Do this by going to. : `Config` -> `Folders` -> `User Folders` -> `Post-Processing Scripts Folder` 
Now browse to the location where they are located and save the new path.

==

![1](https://cloud.githubusercontent.com/assets/7928052/9875008/0283d908-5bab-11e5-842f-ab981049f021.png)

 Config -> Categories

    i. Configure the category which you want to use for CouchPotato (eg. "movies" as set in the CPS Downloader's settings) then select "nzbToCouchPotato.py" as the script that shall be executed after the job was finished by SABnzbd. "Folder/Path" should be set to the location where you want your movies extracted to (the Renamer "From" directory as set up in CPS. Usually just set this as movies to move files to a movies sub-directory in the download completed directory)

    ii. Configure the category which you want to use for SickBeard (eg. "tv" as set in the SickBeard's provider settings) then select "nzbToSickBeard.py" as the script that shall be executed after the job was finished by SABnzbd. "Folder/Path" should be set to the location where you want your movies extracted to (Usually just set this as tv to move files to a tv sub-directory in the download completed directory)


==

![3](https://cloud.githubusercontent.com/assets/7928052/9875011/02a11c48-5bab-11e5-9842-8d4b694031fc.png)

Config -> Switches -> Post-Process Only Verified Jobs (off) Deselect in order to allow for snatching of the next best release from CouchPotatoServer when a download fails.

==

![4](https://cloud.githubusercontent.com/assets/7928052/9875010/02a131d8-5bab-11e5-89f7-439b24692f5c.png)

Config -> Special -> empty_postproc (on) For better handling of failed downloads in version 0.7.5 of SABnzbd a new special parameter named "empty_postproc" was introduced.


    Description of this special parameter according to SABnzbd manual:

    Do post-processing and run the user script even if nothing has been downloaded. 
    This is useful in combination with tools like SickBeard, for which running the 
    script on an empty or failed download is a trigger to try an alternative NZB. 
    Note that the "Status" parameter for the script will be -1. [0.7.5+ only]
==
