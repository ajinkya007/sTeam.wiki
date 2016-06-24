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
These are the various ideas on the enhancement of tools in sTeam collaboration platform.

Features completed :

* [**] Allow relative paths to be checked for editing a document. (example: Each and every group should be checked for the file name and edited, where it is found.)
* [***] fix export-to-git script.
* [***] Make import-from-git script work.
* [**] (debug.pike) When sTeam closes, commandline hangs. This behaviour should be prevented and user should be automatically reconnected.
* [*] if a document changes on the server, while it is loaded with edit.pike, then the user should be alerted.
* [**] Tab completion with debug supporting: Remote sTeam objects Object attributes sTeam constants [ Some more functions can be added for tab completion like get_module("").
* Support for text editors(other than vim) for remote editing of database contents.
* [*] When doc is pike script, it is compiled it inside server. on saving, the compile status should be checked and On fail, error should be presented to user. 