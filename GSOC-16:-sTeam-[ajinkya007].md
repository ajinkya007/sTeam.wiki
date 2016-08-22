#Ajinkya Wavare

An overview of the work done by [ajinkya007](https://github.com/ajinkya007) during Google Summer of code 2016 with FOSSASIA on its project [sTeam](http://github.com/societyserver/sTeam).

The community bonding period saw the creation of a docker image and a debian package for the sTeam server. The integration of the sTeam shell into vi, improvements in the export and import to git scripts, user and group manipulation commands, sending mails through the commandline, viewing logs and the edit script modifications were done subsequently. The later part of GSOC saw that the sTeam-rest repository was restructured, unit and api-end point tests were performed. The new web interface developed was tested.   
The code written during this period by me and siddhant and was merged and the conflicts were resolved. The merged code was tested thoroughly as no automated test integration tool supports pike programming language. Documentation was generated using Doxygen and deployed in the [gh-pages](http://societyserver.github.io/sTeam/files.html) of the sTeam server repository.

A trello board was maintained throughout the course of GSOC 2016.
> Trello Board: [sTeam](https://trello.com/b/M6DSS0BV/steam)  

# Accomplishments

- [Issues Resolved and Pull Requests Submitted for the same](#issues-reported-and-resolved)
- [Commits Merged](#commits-merged)
- [Blog Posts](#the-weekly-blogs)
- [Scrums](#scrums)
- [Further Improvements](#further-improvements)


#Issues Reported and Resolved

## A list of tasks covered and all the Pull requests related to each:

| Tasks                                          | Issue | PR |
|----------------------------------------------------------|:------:| :-------: |
| Make changes in the Makefile for installation of sTeam. |[Issue-25](https://github.com/societyserver/sTeam/issues/25) [Issue-27](https://github.com/societyserver/sTeam/issues/27)|[PR-66] (https://github.com/societyserver/sTeam/pull/66) [PR-67] (https://github.com/societyserver/sTeam/pull/67) |
|Edit script modifications | [Issue-20](https://github.com/societyserver/sTeam/issues/20) [Issue-29](https://github.com/societyserver/sTeam/issues/29) [Issue-43](https://github.com/societyserver/sTeam/issues/43)| [PR-44] (https://github.com/societyserver/sTeam/pull/44) [PR-48] (https://github.com/societyserver/sTeam/pull/48) | 
|Indentation of output in steal-shell.  | [Issue-24](https://github.com/societyserver/sTeam/issues/24)| [PR-42] (https://github.com/societyserver/sTeam/pull/42) |
| Integrate steam-shell into vim or emacs.  | [Issue-37](https://github.com/societyserver/sTeam/issues/37) [Issue-43](https://github.com/societyserver/sTeam/issues/43) [Issue-49](https://github.com/societyserver/sTeam/issues/49) | [PR-41] (https://github.com/societyserver/sTeam/pull/41) [PR-48] (https://github.com/societyserver/sTeam/pull/48) [PR-51] (https://github.com/societyserver/sTeam/pull/51) |
| Improve the import and export from git scripts.  |[Issue-9](https://github.com/societyserver/sTeam/issues/9) [Issue-14](https://github.com/societyserver/sTeam/issues/14) [Issue-16](https://github.com/societyserver/sTeam/issues/16) [Issue-18](https://github.com/societyserver/sTeam/issues/18) [Issue-19](https://github.com/societyserver/sTeam/issues/19) [Issue-46](https://github.com/societyserver/sTeam/issues/46)  | [PR-45](https://github.com/societyserver/sTeam/pull/45) [PR-54](https://github.com/societyserver/sTeam/pull/54) [PR-55](https://github.com/societyserver/sTeam/pull/55) [PR-76](https://github.com/societyserver/sTeam/pull/76) |
| Create, Delete and List the user through commandline  | [Issue-58](https://github.com/societyserver/sTeam/issues/58) [Issue-69](https://github.com/societyserver/sTeam/issues/69) [Issue-72](https://github.com/societyserver/sTeam/issues/72) | [PR-59](https://github.com/societyserver/sTeam/pull/59) [PR-70](https://github.com/societyserver/sTeam/pull/70) [PR-78](https://github.com/societyserver/sTeam/pull/78) |
| Sending Mails through commandline  | [Issue-74](https://github.com/societyserver/sTeam/issues/74) | [PR-85](https://github.com/societyserver/sTeam/pull/85) |
| Generate error logs and display them in CLI| [Issue-83](https://github.com/societyserver/sTeam/issues/83) |[PR-86](https://github.com/societyserver/sTeam/pull/86) |
| Create a file of any mime type from command line.| [Issue-79](https://github.com/societyserver/sTeam/issues/79) |[PR-82](https://github.com/societyserver/sTeam/pull/82) |
| Add more commands for group operations. | [Issue-80](https://github.com/societyserver/sTeam/issues/80) |[PR-84](https://github.com/societyserver/sTeam/pull/84) |
| Add more utility to the steam-shell | [Issue-56](https://github.com/societyserver/sTeam/issues/56) [Issue-71](https://github.com/societyserver/sTeam/issues/71) [Issue-73](https://github.com/societyserver/sTeam/issues/73) | [PR-57](https://github.com/societyserver/sTeam/pull/57) [PR-75](https://github.com/societyserver/sTeam/pull/75) [PR-81](https://github.com/societyserver/sTeam/pull/81) |
|Restructure the sTeam-rest repository |[List of Issue's](https://github.com/societyserver/steam-rest/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20created%3A2016-07-01..2016-07-06%20) |[List of PR's](https://github.com/societyserver/steam-rest/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20created%3A2016-07-01..2016-07-08) |
| Write test cases to test sTeam-rest api   | [List of Issue's](https://github.com/societyserver/steam-rest/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20created%3A2016-07-07..2016-07-31)|[List of PR's](https://github.com/societyserver/steam-rest/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20created%3A2016-07-07..2016-07-31) |
| Create a debian package and a docker image for easy deployment  |[Create docker image](https://hub.docker.com/r/ajinkya007/societyserver/) | [Docker Image](https://hub.docker.com/r/ajinkya007/societyserver/) |
| Document the work done  | [Issue 149](https://github.com/societyserver/sTeam/issues/149) |  [sTeam Server Structure](https://github.com/societyserver/sTeam/wiki/sTeam-Server-Structure), [sTeam Server Documentation](http://societyserver.github.io/sTeam/files.html)|
| Test the web-interface | ✓ | ✓ |

#Commits Merged

During the course of GSOC 2016, work was done on the [sTeam](https://github.com/societyserver/sTeam) and [sTeam-rest](https://github.com/societyserver/steam-rest) repositories. 
### 1. The work done on the sTeam repository.
We have combined all the work into two branches for the ease of creating a debian package.
The commits made by me in each branch can be seen here.
* 
[gsoc2016-societyserver-devel](https://github.com/societyserver/sTeam/commits/gsoc2016-societyserver-devel?author=ajinkya007)
* 
[gsoc2016-source](https://github.com/societyserver/sTeam/commits/gsoc2016-source?author=ajinkya007)

### 2. The work done on the sTeam-rest repository

The push request's sent for the issue's are yet to be merged in the main repository. The list of PR's for the sTeam-rest repository.

[sTeam-rest PR's](https://github.com/societyserver/steam-rest/pulls?utf8=%E2%9C%93&q=is%3Apr%20author%3Aajinkya007)  

#The weekly blogs  
The blogs summarizing the work done during the week were published on my personal website.
These can be found on [Weekly Blogs](http://ajinkya007.in/category/gsoc-2016/)   
All the blogs can also be found on the [Fossasia blog](http://blog.fossasia.org/author/ajinkya-ramesh-wavare/).  
The list in reverse chronological order is as follows.
  * [sTeam Server Object permissions and Doxygen Documentation](http://blog.fossasia.org/steam-server-object-permissions-and-doxygen-documentation/)
  * [sTeam Server Peer Review and Merging.](http://blog.fossasia.org/steam-server-peer-review-and-merging/)
  * [sTeam REST API Unit Testing](http://blog.fossasia.org/steam-rest-api-unit-testing/)
  * [sTeam API Endpoint Testing](http://blog.fossasia.org/steam-api-endpoint-testing/)
  * [Generating Documentation and Modifying the sTeam-REST API](http://blog.fossasia.org/generating-documentation-and-modifying-the-steam-rest-api/)
  * [Pike](http://blog.fossasia.org/pike/)
  * [sTeam REST API](http://blog.fossasia.org/steam-rest-api/)
  * [sTeam demo](http://blog.fossasia.org/demo-tape/)
  * [Extending sTeam shell commands](http://blog.fossasia.org/commands-at-your-service/)
  * [Increasing utility of sTeam tools](http://blog.fossasia.org/destruction-breeds-creation/)
  * [Improvements in sTeam shell and export script](http://blog.fossasia.org/tabs-logs-and-export/)
  * [Enhancement of steam-shell plugin and Import from git](http://blog.fossasia.org/enhancement-of-steam-shell-plugin-and-import-from-git/)
  * [Integrate sTeam-shell into Vi and Indentation of output](http://blog.fossasia.org/integrate-steam-shell-into-vi-and-indentation-of-output/)

#Scrums

Scrum reports were posted on the #steam-devel on irc.freenode.net and sTeam google group.
The [sTeam trello board](https://trello.com/b/M6DSS0BV/steam) also has everyday scrum reports.

#Further Improvements

1. sTeam command line lacks the functionality to read and set the object access permissions. sTeam function analogous to getfacl() to change the sTeam server object permisssions.
2. sTeam debian package for easy installation of the sTeam server. The debian package is yet to be fully packaged. 
