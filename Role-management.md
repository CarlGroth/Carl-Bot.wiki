These commands are for administrators to manage role assignments in their servers. The permissions required for each of these are simply to be able to assign them normally, with an exception made to !rank and !ranks as they are meant for users. [This page does not go over reaction roles, click this text to go there instead](https://github.com/CarlGroth/Carl-Bot/wiki/Reaction-Roles)

|Name| Example   |Usage
|---|---|---|
|**!role \<member\> \<role\>** | !role @Carl#0001 fortnite pro | Adds/removes a role from the specified member |
|**!role add \<member\> \<role\>** | !role add @Carl#0001 idiot | Adds a role to the specified member|
|**!role remove \<member\> \<role\>** | !role remove @Carl#0001 idiot | Removes a role from the specified member |
|**!role color \<role\> [color]** | !role color weeb #eeaaee | Changes the color of a role |
|**!role all \<role\>** | !role all peon | Adds a role to every single member. |
|**!role bots \<role\>** | !role bots metallic overlord | Adds a role to every single bot. |
|**!role humans \<role\>** | !role humans flesh haver | Adds a role to all non-bots |
|**!role in \<base_role\> \<role\>** | !role in "movie fan" game of thrones | Adds a role (\<role\>) to all members with the \<base_role\> role. In the previous example, all members with the movie fan role would be assigned the game of thrones role. |
|**!role rall \<role\>** | !role rall admin | Removes a role from all members.|
|**!role rbots \<role\>** | !role rbots people | Removes a role from all bots. |
|**!role rhumans \<role\>** | !role rhumans metallic | Removes a role from all humans. |
|**!role rin \<base_role\> \<role\>** | !role rin weeb cool dude | Removes a role from all members with the base_role. Previous example would have removed the "cool dude" role from all weebs. |
|**!role \[removeall\|purge\|clear\] \<member\>** | !role removeall @dumbguy#1337 | Removes all roles from a member. |
|**!temprole \<member\> \<when\> \<role\>** | !temprole @coolguy#0001 24h birthday boy | Adds a role for some time and removes it after the time is up. Time can be either before or after the role name. |
|**!addrank \<roles...\>** | !addrank fortnite weeb "f1 fanatic" "koishi fanboy" "tomato lover" | Adds one or more roles so that **any** member can assign it to themselves. |
|**!removerank \<roles...\>** | !removerank fortnite "f1 fanatic" | Removes a rank so that it can no longer be self assigned. |
|!rank \<role\> | !rank fortnite | Adds/removes the role to the person who used the command. |
|!ranks | -- | Lists all whitelisted ranks. |
