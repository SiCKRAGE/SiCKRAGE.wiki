** This page try's to answer the most commonly asked questions.

Q: I have problems with speciual characters (é etc.) What can i do.?
A: Its always a good idea to make sure your using UTF-8 locale's to avoid unicode decoding issues so please  perform the following commands if your using a unix operating system

Add the following lines of code to your ~/.bashrc and ~/.profile files:
Code:

export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8

Run this command after:
Code:

source ~/.bashrc

Q: I have problems updating or my installation got corrupt. What now.?
A: Do a Git reset so that your installation is refreshed. : 
git remote add upstream https://github.com/SiCKRAGETV/SickRage.git
git fetch upstream
git checkout master
git branch -u upstream/master
git reset --hard upstream/master
git pull
