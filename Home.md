# Welcome to the Passvault wiki!
---
The Passvault desktop version is a simple command line client that can run on any system with Java 7 or later installed. Accounts can synced to other systems running Passvault as well as the [[Android client version|https://play.google.com/store/apps/details?id=com.erikdeveloper.passvault]] using either your own sync gateway or a free service sync gateway which will require registering an account on.

[Installation](#installation)  
[[Usage|Usage]]  
[[Known Issues (links to another project)|https://github.com/ErikDeveloperNot/Android_PassVault/wiki/Known-Issues]]  
[[Work Arounds (links to another project)|https://github.com/ErikDeveloperNot/Android_PassVault/wiki/Work-Arounds]]

## Installation

Download the [[latest release|https://github.com/ErikDeveloperNot/Passvault/blob/master/Passvault/release/Passvault-1.0.zip]] and unzip it into the desired installation directory.
---
### Linux/Mac  
* Run  `./install.sh`
* On Mac this will create a Passvault application and copy it to the desktop
* On Linux it will modify the passvault.sh script with the correct directory path and copy a launcher to the desktop   
  
### Windows
* Run `install.bat`
* This will modify the passvault.bat file with the install directory path and create a shortcut on the desktop  
  
### Non-GUI Linux and other flavors of UNIX
* Run `./install.sh`
* This will modify the passvault.sh script with the correct directory path.  
---
_Tested operating systems, Ubuntu 16, CentOS 7, macOS Sierra, Windows 10_