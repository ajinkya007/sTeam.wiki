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

These will be implemented throughout the summer in GSOC'16 
> Note: The tasks have been written considering their ease, priority and order of development by the user individually. 

| Tasks                                          | aj007 | siddhant | Issue | 
|------------------------------------------------|:-----:|:--------:| :----------:|
| Fix the edit script. |  |  X | [Issue-34](https://github.com/societyserver/sTeam/issues/34)| 
| Extend edit command for multiple files. Each file opens in its own tab|| X | [Issue-38](https://github.com/societyserver/sTeam/issues/38)|
| Implementing TLS for COAL to make it COALS. | | X | [Issue-47](https://github.com/societyserver/sTeam/issues/47) 
| Add the functionality to open files from inside vim| | X | [Issue-53](https://github.com/societyserver/sTeam/issues/53)
| Write a plugin to make closing of files easier by closing the logs automatically.| | X |
| Add the command to create groups to steam-shell. | | X | 
| Add login command to allow relogin in debug.pike | | X |  
| Add a command similar to look to debug.pike | | X |  
| Integrate steam-shell into vim or emacs. | X | | [Issue-37](https://github.com/societyserver/sTeam/issues/37) |
| Improve the import and export from git scripts. | X | | 
| Sending Mails through commandline | X | | 
| Create user through commandline | X ||
| Generate error logs and display them in CLI| X | |
| Add more utility to the steam-shell| X | |
| Testing the REST API and keep it stable| X ||
| write test cases to test sTeam | X ||
| Collaborate to the web interface and make utilities accessible from CLI | X ||
| Test the web-interface and write test cases| X ||
| Create a .deb and rpm package, docker image and salt configuration module for easy deployment | X ||
| Document the work done | X ||


###Roadmap and Work Distribution of sTeam-web-interface for GSOC-2016

These will be implemented throughout the summer in GSOC'16

| Tasks - High Priority                          | Links |
|------------------------------------------------|:-----:|
| Implement controller for create room/document modals | [Issue-1](https://github.com/AkhilHector/sTeam-web-UI/issues/1) |
| Give scope for drag/move mechanisms | [Issue-2](https://github.com/AkhilHector/sTeam-web-UI/issues/2) |
| Implementing Search and Sort functionality | [Issue-3](https://github.com/AkhilHector/sTeam-web-UI/issues/3) |
| Support for mp3 files | [Issue-4](https://github.com/AkhilHector/sTeam-web-UI/issues/4) |
| Extend interface's support different mime-types | [Issue-5](https://github.com/AkhilHector/sTeam-web-UI/issues/5) |
| Integrate an Editor to the work area | [Issue-6](https://github.com/AkhilHector/sTeam-web-UI/issues/6) |
| Enable save option to the editor | [Issue-7](https://github.com/AkhilHector/sTeam-web-UI/issues/7) |
| Integrate the comments controller | [Issue-8](https://github.com/AkhilHector/sTeam-web-UI/issues/8) |
| Gulp the things | [Issue-9](https://github.com/AkhilHector/sTeam-web-UI/issues/9) |
| | | 
|**Tasks - Medium Priority**                         | **Links** |
| Give scope to the user to recover forgotten password | [TBD]() |
| Enable Users to Signup using the new web interface | [TBD]() |
| Add a contact page to the new web interface | [TBD]() |
