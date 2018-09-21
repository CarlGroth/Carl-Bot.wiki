Music is (at least currently) a premium feature offered to patrons or those who have donated (contact Carl#0001 for a one time payment)

<a href="https://www.patreon.com/bePatron?u=11251319"><img alt="become a patron" src="https://c5.patreon.com/external/logo/become_a_patron_button.png" height="35px"></a>

### Music management
|Name |Example  |Usage
|---|---|---|
|**!music** | -- | Displays the music settings for the server.|
|**!music announce \<mode\>** | !music announce mention | Changes the bot announcement when a new song is played, settings are off, on and mention which will ping the requester. |
|**!!music mode \<mode\>** | !!music mode selective |  Decides who can use undisruptive music commands. Values are ffa, restrictive, selective and djonly. ffa simply has no rules, everyone can always do anything. Restrictive is what I imagine 99% of servers will want to use as it restricts things like skipping, changing the volume etc. to djs and mods (manage server). Selective lets you choose exactly which members can use undisruptive commands. Dj only is what it says on the tin, it only lets mods and djs use any commands. |
|**!music [blacklist\|bl] \<members...\>** | !music bl @Carl#0001 @Kintark#0588| Blacklists some members from using commands, only works for restrictive. |
|**!music [unblacklist\|unbl] \<members...\>** | !music unbl @Kintark#0588 | Unblacklists some members. |
|**!music [whitelist\|wl] \<members...\>** | !music wl @Carl#0001 @Kintark#0588| Whitelists from members. Only works for selective. |
|**!music [unwhitelist\|unwl] \<members...\>** | !music unwl @Kintark#0588 | Unwhitelists some members. |
|**!music [dj\|djrole] [role]** | !music dj MUSIC OVERLORD | Sets the role as the dj role, pass no role to remove. |
|**!music [limit\|sl\|skiplimit] \<votes\>** | !music limit 3 | Total number of voteskips required to skip a song. |
|**!music [ratio\|sr\|skipratio] \<percentage\>** | !music sl 65 | Percentage of non-bot, non-deafened members required to skip a song. |
|**!music [maxqueue\|mq] \<limit\>** | !music mq 300 | Limits the maximum size of the queue. |
|**!music [userqueue\|uq] \<limit\>** | !music uq 2 | Limits a member to a specified number of songs queued at once.|

### Music commands
Mod commands are as always in **bold**, unlike normal commands however, these mod only commands are also available to DJs. 

|Name |Example  |Usage
|---|---|---|
|!play <name/link> | !play despacito | Plays the song or playlist from youtube (including livestreams), bandcamp, soundcloud, vimeo, mixer, direct file links. |
|!find \<query\> | !find momoland | Searches youtube for videos matching your query. You can then respond with the number next to the result to enqueue that result. |
|!when \<index\> | !when 3 | Estimates when the song at the specified index will be played |
|!queue | -- | Shows the queue, paginated and the full duration of the playlist. |
|!np | -- | Shows the current song being played. |
|**_!skip_** | -- | Skips if you're a mod or if you requested the song, voteskips otherwise. |
|!oops | -- | Removes your last queued track (can be used multiple times) | 
|**!movetofront \<index\>** | !movetofront 27 | Moves the specified song to the head of the queue but does not play it |
|**!skipto \<index\>**  | !skipto 22 | Skips the song and all songs inbetween to play the specific song |
|**!link [channel]** | !link #cool-tunes | The linked channel is where all announcements show up. |
|**!seek \<time/timestamp\>** | !seek 2:21 !seek -27 | If you give it a MM:SS formatted timestamp it will jump to that part of the song, else it works relative to its current position. |
|**!stop** | -- | Clears the queue and stops playing the current song. |
|**!pause** | -- | Pauses the song. |
|**!resume** | -- | Resumes the song.|
|**!volume \<percentage\>** | !volume 75 | Changes the volume between 1 and 150% (100 is pretty loud as you can probably tell) |
|**!shuffle** | -- | Shuffles the playlist. 
|**!repeat** | -- | Repeats the playlist (the normal kind, not just the same song over and over again) |
|**!remove \<index\>** | !remove 27 | Removes the song at the specified index |
|**!disconnect** | -- | Disconnects the bot from the voice channel and clears the queue. |
|**!summon [channel]** | !summon jamming | Summons the bot to your channel or to the specified one.
