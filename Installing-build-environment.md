### On old laptop:

* Install linux mint 17 xfce
 * -> gcc at version 4.8.2
* download and install qt5 + tools from http://qt-project.org/downloads
* `sudo apt-get install git git-gui gitk`
* configure git user name and email 
 * https://help.github.com/articles/setting-your-username-in-git 
* `sudo apt-get install g++`
 * -> g++ at version 4.8.2
* `sudo apt-get install libgl-dev`
* `sudo apt-get install libasound-dev`
* `sudo apt-get install libjack-jackd2-dev`
 * note: libjack-dev has some dependency issue, so used the above

Note: need to install qjackctl (using apt-get). This will install jackd2. Set realtime mode on when requested upon install

### On dev laptop:

* idem
* sudo apt-get install libgl1-mesa-dev for installing libgl-dev (?)