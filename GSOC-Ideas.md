- [X] Generate docker image
  - https://registry.hub.docker.com/u/dolftax/steam/

- [ ] Integrate etherpad-lite

##New Ideas 

  * Integrate the sTeam shell into vim or emacs.
  * Open multiple tabs in single window while using edit.pike

##These are the various ideas on the enhancement of tools in sTeam collaboration platform,

 * [***] Implementing TLS with pike clients.
 * Packaging to simplify deployment of sTeam
 * creating groups; adding people to groups; requesting membership through commandline.
 * Error-free installation of sTeam. (atleast add solutions to the error messages)

edit.pike:
 * Run only one instance of editor and open tabs for multiple files.

improvements to the debug client:
Make debug client more interactive.
 * [*] Commands to show: current location list objects list gates to other locations.
 * [*] Change location(enter a room,leave a room) and use objects.
 * send and receive chat messages
 * a "login" command to allow re-login as a different user.

Please feel free to add ideas on this list.

###Roadmap and Work Distribution on sTeam for GSOC-2016  

| Tasks                                          | aj007 | siddhant | 
|------------------------------------------------|:-----:|:--------:| 
| Fix the edit script. |  |  X |  
| Implementing TLS for COAL to make it COALS. | | X | 
| Add the functionality to open multiple tabs in vim for multiple files.| | X |
| Add the command to create groups to steam-shell. | | X | 
| Add login command to allow relogin in debug.pike | | X |  
| Add a command similar to look to debug.pike | | X |  
| Integrate steam-shell into vim or emacs. | X | | 
| Simplifying the deployment of sTeam | X | | 
| Improve the import and export from git scripts. | X | | 
| Sending Mails through commandline | X | | 
