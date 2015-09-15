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

**Lets get started :**

![2](https://cloud.githubusercontent.com/assets/7928052/9875009/02a04048-5bab-11e5-9f25-a14f4fa42566.png)

First step is to let SABnzb know where the NZBtoMedia scripts are located.  
Do this by going to. : `Config` -> `Folders` -> `User Folders` -> `Post-Processing Scripts Folder`  
Now browse to the location where they are located and save the new path.  

==

![1](https://cloud.githubusercontent.com/assets/7928052/9875008/0283d908-5bab-11e5-842f-ab981049f021.png)

The second step is to setup the categories. When SickRage sends an nzb to SABnzb it adds a tag. the defealt is `tv`. The Categories allow to run a script when a certain tag is sent/found by SABnzb.  
In our case we want to do this with the tag `tv` that SickRage uses.  
Go to : `Config` -> `Categories`  

See if there is already a category called `tv` and if not create one.  
Than select in the `Script` column "nzbToSickBeard.py" as the script needs to be executed after the file was downloaded by SABnzbd. (In case there are no scripts the select, than make sure you have sett the correct scripts folder mentioned in the previous step.)  

The "Folder/Path" doesn't need to be set, but if you are having problems than set to the location where you want your movies extracted to (Usually just set this as tv to move files to a tv sub-directory in the download completed directory)


==

**The next steps are not necessary but recommended.** 


![3](https://cloud.githubusercontent.com/assets/7928052/9875011/02a11c48-5bab-11e5-9842-8d4b694031fc.png)

Go to : `Config` -> `Switches` -> `Post-Process Only Verified Jobs (off)`  
And deselect, in order to allow for snatching of the next best release. (mainly used with CouchPotatoServer if a download fails.)  

==

![4](https://cloud.githubusercontent.com/assets/7928052/9875010/02a131d8-5bab-11e5-89f7-439b24692f5c.png)
With the release of SABnzbd version 0.7.5 a a new special parameter named "empty_postproc" was introduced. This allows for better handling of failed downloads.  
Go to : `Config` -> `Special` -> `empty_postproc (on)`  
And change the setting to off.   

==

A successful run of the script should look like this in SABnzb. :  

![5](https://cloud.githubusercontent.com/assets/7928052/9875691/7c80c36a-5bb0-11e5-82a6-f4b7ae23076b.png)

