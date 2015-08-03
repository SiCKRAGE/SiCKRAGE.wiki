

##Configuration Guides

New to Sickrage? And want to know how all the features work and how to setup those.? Take a look at the configuration guide below.

Configuration guides for SickRage:  
http://www.htpcguides.com/configure-sickrage-usenet-torrent-tv/

How to migrate Shows library from SickBeard to SickRage?  
http://www.htpcbeginner.com/sickbeard-to-sickrage-migration/  


##Installation Guides

SickRage can be installed on many different OS systems. Below you will find guides for many of them.

`Synology:`  
http://www.htpcguides.com/screenshot-guide-to-install-sickrage-on-synology-nas/  
http://www.crisi.ch/sickrage-on-synology-nas/  
http://markvandersterren.nl/software/installeren-sickrage-op-windows-7/ (DUTCH!)  
http://www.snelrennen.nl/synology/sickrage/ (DUTCH!)   
(Note, Most guides use sickbeard-custom for installation, but that isn't necessary anymore. Now there is an official SickRage Package on SynoCommunity.)

`Windows:`  
http://www.htpcguides.com/install-sickrage-windows-usenet-torrent-tv/  

`System Service on All Windows Versions:`  
http://www.htpcguides.com/create-sickrage-system-service-windows-versions/  

`Windows System Service v2:`  
http://www.htpcguides.com/create-sickrage-windows-system-service-v2/  

`Windows basic`  
https://sickrage.tv/forums/forum/help-support/general-support/3076-installing-sickrage-on-windows?p=3108#post3108  

`Mac:`  
http://www.htpcguides.com/install-sickrage-mac-osx-usenet-torrent-tv/  

`QNAP`  
http://www.tweaking4all.com/home-theatre/sickrage-qnap/ (outdated!)  

`Debian/Ubuntu 14.04 with Upstart:`  
http://www.htpcguides.com/install-sickrage-ubuntu-14-04/  

`Debian/Ubuntu 15.x with systemd:`  
http://www.htpcguides.com/install-sickrage-ubuntu-vivid-vervet-15-x-and-later/  

`Ubuntu Vivid Vervet 15.x and Later:`  
http://www.htpcguides.com/install-sickrage-ubuntu-vivid-vervet-15-x-and-later/  

`Ubuntu 14.04`  
http://strongcheese.com/index.php/sickrage-sickbeard/1-installing-sickrage-sickbeard-for-torrents-on-ubuntu  

`Debian/Ubuntu with init.d script:`  
https://sickrage.tv/forums/forum/help-support/general-support/6013-sickrage-ubuntu-install-guide  

`Video Debian/Ubuntu systems`  
https://www.youtube.com/watch?v=KB77kel7p2g  

`uninstall SickRage Ubuntu Linux`  
http://www.htpcbeginner.com/uninstall-sickrage-ubuntu-linux/  

`Install SickRage on Ubuntu in a few simple steps`  
http://www.htpcbeginner.com/install-sickrage-on-ubuntu/  

`Raspberry Pi:`  
http://www.htpcguides.com/install-sickrage-raspberry-pi-usenet-torrent-tv/  
http://www.dennisjanssen.be/tutorials/raspberry-pi-media-center/  

`Reverse Proxy with Nginx on Linux:`   
http://www.htpcguides.com/configure-sickrage-reverse-proxy-nginx/  

`XBian`  
http://forum.xbian.org/thread-2650.html  

`Centos 7`  
http://deviantengineer.com/2015/06/usenet-centos7/  
https://registry.hub.docker.com/u/jervine/docker-centos-sickrage/  

`WD`  
http://community.wd.com/t5/WD-My-Cloud/APP-SickRage-v4-0-29-for-firmware-V4-06-2015/td-p/881741  

`NAS4Free`  
http://forums.nas4free.org/viewtopic.php?t=8533  

`FreeNAS`  
https://sickrage.tv/forums/forum/help-support/freenas-support/18800-plugins-freenas-9-2-1-7-transmission-sickrage  
https://www.jruehlig.com/wordpress/installation-configuration-of-freenas-plugins/  

`Drobo`  
http://www.drobospace.com/forums/showthread.php?tid=142812  

`openmediavault`  
http://forums.openmediavault.org/index.php/Thread/7668-SickRage-Plugin-Installation/?postID=70989#post70989  

`Feral Hosting`  
https://www.feralhosting.com/faq/view?question=281  



We like to thank all who contributed to the guides, but especially we want to thank http://www.htpcguides.com for providing us with many of those quality guides.




## CENTOS 6
The following instructions are for installing SickRage on CentOS 6.

The installation should also be applicable to RHEL 6 and Fedora (12, 13, or 14) with minimal changes.

The installation assumes that you're not using the root user to install/run sickrage - the entries for **user:group** throughout the document will have to be modified to match your user configuration.

1. Install rpmFusion non-free repository 
    The repository is needed for unrar installation

   ```bash
   sudo rpm -ivh http://download1.rpmfusion.org/nonfree/el/updates/6/i386/rpmfusion-nonfree-release-6-1.noarch.rpm
   ```

2. Install prerequisites

   ```bash
    sudo yum install python-cheetah unrar wget git 
    ```

3. Clone sickrage git repo

    ```bash
    sudo git clone https://github.com/echel0n/SickRage.git /usr/share/sickrage
    ```

4. Set correct ownership

    ```bash
    chown -R user:group /usr/share/sickrage
    ```

5. Copy init file to system init

    ```bash
    sudo cp /usr/share/sickrage/init.fedora /etc/init.d/sickrage
    ```

6. Make init file executable

    ```bash
    sudo chmod +x /etc/init.d/sickrage
    ```

7. Modify init file

    ```bash
    sudo sed 's|/etc/sysconfig/sickbeard|/etc/sysconfig/sickrage|' -i /etc/init.d/sickrage
    ```

8. Create configuration file /etc/sysconfig/sickrage with the following content

    ```bash
    # SickRage service configuration
    
    #run SickRage as
    SR_USER=media
    SR_HOME=/usr/share/sickrage
    SR_DATA=/usr/share/sickrage
    SR_PIDFILE=/usr/share/sickrage/sickrage.pid
    
    #gui address, eg: \${protocol}://\${host}:\${port}/home/
    protocol=http
    host='<<< hostname or IP >>>' #example host=mymachine
    port='<<<Desired Port>>>'     #example port=8081
    
    #leave blank if no username/password is required to access the gui
    username=
    password=
    
    #use nice, ionice, taskset to start SickRage
    nicecmd=
    #  example: nicecmd="nice -n 19 ionice -c3"
    ```

9. Add the sickrage service to system services
    
    ```bash
    sudo chkconfig --add sickrage
    ```

10. Configure sickrage service to start on system startup
    
    ```bash
    sudo chkconfig sickrage on
    ```

11. Start sickrage service
    
    ```bash
    sudo service sickrage start
    ```

All done, verify that SickRage is accessible at gui address, eg: http://mymachine:8080/sickrage

Celebrate with some impromptu dancing!!