# Java Bot Commands  
  
## Table of contents  
* [Manager](#manager)  
* [Bouncer](#bouncer)  
 * [Lockskip Reasons](#lockskip-reasons)  
  * [Test](Commands/_edit)  
* [User](#user)  
  
  
# Here are some commands that might be useful to you  
  
X specifies a number  
Arguments between ( ) are optional


Manager
========

|Command | Arguments |  Description |
|:------:|:---------:|:--------------------------------------:|
|!clearchat | NONE |clears the chat |
|!cycle | NONE | toggle DJ cycle |
|!language | (language) | specify the language you would like the bot to use |
|!logout | NONE | logs out account bot is hosted on |
|!refresh | NONE | refreshes the browser of whoever runs the bot |

Bouncer
========

|Command | Arguments |  Description |
|:------:|:---------:|:--------------------------------------:|
|!add | @user | add user to the waitlist |
|!autoskip | NONE | skips songs automatically when they're done (use when the circles-bug happens) |
|!deletechat | @user | delete all the chats by a certain user |
|!lock | NONE | lock the waitlist |
|!lockdown | NONE | lock down the room: only staff can chat |
|!move | @user (X) | moves user to position X on the waitlist, default is position 1 |
|!remove | @user | remove user from the waitlist |
|!roulette | NONE | start a roulette |
|!songstats | NONE | toggle song statistics |
|!unlock | NONE | unlock the waitlist |
|!active | (X) | shows how many users chatted in the past X minutes. If no X specified, 60 is set as default |
|!afkreset | @user | resets the afk time of user |
|!afktime | @user | shows how long user has been afk |
|!autodisable | NONE | toggle the autodisable |
|!ban | @user | bans user for 1 day |
|!blacklist / !bl | blacklistname | add the song to the specified blacklist |
|!blinfo | NONE | get information required to blacklist a song |
|!dclookup / !dc | (@user) | do dclookup for user |
|!english | @user | ask user to speak english (asked in the language they set plug to) |
|!eta | (@user) | shows when user will reach the booth |
|!filter | NONE | toggles the chat filter |
|!jointime | @user | shows how long the user has been in the room |
|!kick | (X) | kicks user for X minutes, default is 0.25 minutes (15 seconds) |
|!lockskip | (reason) | skip the song and move the dj back up (the position can be set with !lockskippos) |
|!mute | @user (X) | mute user, for X minutes if X is specified, otherwise for an undefined period |
|!restricteta | NONE | toggles the restriction on eta: grey users can use it once an hour |
|!sessionstats | NONE | display stats for the current session |
|!skip | NONE | skip the current song |
|!status | NONE | display the bot's status and some settings |
|!unban | @user | unban user |
|!unmute | NONE | unmute user |
|!voteratio | @user | display the vote statistic for a user |
|!whois | @user | returns plug related information about user |

Lockskip Reasons
=================
|Reason |
|:------:|
|theme |
|blacklist |
|troll |

User
=====

|Command | Arguments |  Description |
|:------:|:---------:|:--------------------------------------:|
|!8ball | (message) | ask the bot a question, the bot will return random variations of a yes or no answer. |
|!autowoot | NONE | links to PlugCubed, the advised script/plugin to use for autowooting |
|!ba | NONE | explains the Brand Ambassador rank |
|!cookie | (@user) | give a cookie to user |
|!dclookup / !dc | NONE | use dclookup on yourself |
|!emoji | NONE | a link to a list with emoji's |
|!eta | NONE | shows how long before you reach the booth |
|!fb | NONE | links to the room's Facebook page (if set in the settings) |
|!ghostbuster | @user | checks if user is ghosting |
|!gif | (message) | returns gif (from giphy) related to the tag provided. Returns a random gif if no tags are provided. |
|!help | NONE | links to an image to help get people started on plug |
|!join | NONE | join the roulette if it's up |
|!leave | NONE | leave the roulette if you joined |
|!link | NONE | when the user is the DJ, give a link to the current song |
|!op | NONE | links to the OverPlayed list (if set in the settings) |
|!ping | NONE | pong! |
|!purchase | NONE | returns link to purchase more plug notes |
|!rules | NONE | links to the rules (if set in the settings) |
|!theme | NONE | links to the room's theme (if set in the settings) |
|!website | NONE | links to the room's website (if set in the settings) |
|!youtube | NONE | links to the room's youtube page (if set in the settings) |