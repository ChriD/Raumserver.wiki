* Download the installer application for your operating system and extract it  
_[download Raumserver-Installer for windows](http://bassmaniacs.com/data/appBinaries/raumserverInstaller/currentVersion/raumserverInstaller_windows.zip)_  
_[download Raumserver-Installer for linux x64](http://bassmaniacs.com/data/appBinaries/raumserverInstaller/currentVersion/raumserverInstaller_linuxX64.tar.gz)_

* If you are on Windows, install Visual Studio C++ 2013 Runtimes from here if you have problems with missing dll's  
_[VS2013 C++ Runtimes](https://www.microsoft.com/de-de/download/details.aspx?id=40784)_  
Please use 32bit libs due the installer is built with 32bit

* Be sure you have SSH Access to the raumfeld device you want to install the server  
_For information how to get SSH-Access to a raumfeld device click [here](https://github.com/ChriD/Raumserver/wiki/How-to-get-SSH-Access-to-a-raumfeld-device)_

* Start the installer, look at the Welcome page, donate ;-) and and click 'Next'

* Choose the network card which is connected to the network where the raumfeld devices resides and click 'Next'

* Now the installer searches for online raumfeld devices. Wait till the prefered device ist listed.  
_If your device is not listed be sure you have selected the correct network adapter and that the device(es) are online (started)_

* Choose the device you want to install the server to.  
After you have chosen the device click 'Install' or 'Update'. You may even choose 'Delete' to remove a installed server  
_There are icons on in the device list that informs you if there is ssh access to the device or if there is already a server installed._

* Now wait till install is finished.  
_This may take a while because the installer application does look for new versions of the server on the net and will download and extract it._

* Install may be a success or may throw errors. If there are errors check the install log.

* After reboot of the device the server should start within a minute.

* <b>ATTENTION!</b>  
Currently the raumserver daemon will be removed when updating the raumfeld device to a new raumfeld version
and has to be reinstalled again with the installer  
I am in contact with the raumfeld developers to solve this issue.