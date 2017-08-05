# Welcome to the Passvault wiki!
---
The Passvault desktop version is a simple command line client that can run on any system with Java 7 or later installed. Accounts can synced to other systems running Passvault as well as the [[Android client version|https://play.google.com/store/apps/details?id=com.erikdeveloper.passvault]] using either your own sync gateway or a free service sync gateway which will require registering an account on.

[Installation](#installation)  
[[Usage|Usage]]  
[[Known Issues|https://github.com/ErikDeveloperNot/Android_PassVault/wiki/Known-Issues]]  
[[Work Arounds|Work Arounds]]

### Installation

Download the [[latest release|https://github.com/ErikDeveloperNot/Passvault/blob/master/Passvault/release/Passvault-1.0.zip]]  
  
1. Unzip the release in the directory you want to install in.
2. This will create a script file passvault.sh and hidden directory .passvault
3. Run the following command from a terminal window in the directory Passvault was unzipped into. 
`chmod 744 passvault.sh`
4. Edit the passvault.sh script with `vi` or any editor you are comfortable with.
5. Optionally you can set your systems PATH variable to include this directory or create a symbolic link to passvault.sh from a directory in your current path. 