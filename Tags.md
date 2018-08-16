Tags can get complicated, see [advanced tag usage](https://github.com/CarlGroth/Carl-Bot/wiki/Tags---Advanced-Usage) for a more thorough explanation of the tagscript

|Name|Aliases   |Args   |Example   |Usage
|---|---|---|---|---|
|!tag   |tag get   |lookup   |!classdiscords   |This is how you get tags after they're saved.   |
|!tag create   |add, +    |tagname tagcontent   |!tag + test Hello world   |Makes a tag named test with the content Hello world.   |
|!tag remove | delete - del | tagname | !tag - test | Removes a tag |
|!tag ++   |--   |A pastebin link   |--   | Since tags can have an output shorter than their length, using !tag ++ allows you to make them  |
|!tag append   |+=   |tagname tagcontent   |!tag += test and my mom   |Adds tagcontent to an already existing tag   |
|!tag alias   | a  |alias tagname   |!tag alias testing test   | Creates a link to an already existing tag, changes made to the original tag means the aliased tag will also be changed. The name you want for the alias is the first argument, the already existing tag is the second.  |
|!tag raw | -- | tagname | !tag raw test | retrieves a tag with its markdown (bold, italic, tagscript etc.) removed. | 
|!tag edit   |e   |tagname tagcontent   |!tag e test bye world   |Edits the content of an already existing tag.   |
|**!tag nsfw**   |--   |tagname   |!tag nsfw test   |Restricts the tag so that it can only be used in channels marked as nsfw   |
|**!tag restrict**   |--   |tagname   |!tag restrict test   |To prevent big tags cluttering your chatty channels, this will make the bot post the content in the bot-channel and ping the author.   |
|!tag stats   |--   |[member]   |!tag stats @Carl#0080   |Shows information about the servers tags (uses, top 3, total number of tags). If you mention someone, it will show their tags instead.   |
|!tag info   |--   | tagname  |!tag info test   | Shows some stats collected about the tag, uses, creation date, last update, owner.  |
|**!tag ownership** | own | -- | -- | With this enabled (disabled by default) tags are 'owned' meaning that unless you're a mod, you can't edit, append or delete other people's tags (You can still create aliases to people's tags) |
| **!tag modonly** | -- | -- | -- | With this enabled, only mods can manage tags, non-mods can still use them.|
| **!tag prompt** | -- | -- | -- | Know how trying to create a tag that already exists asks you if you want to edit, or append? With this disabled (enabled by default) it will default to editing the tag |
| !tag claim | -- | tagname | !tag claim realms | Claims a tag from a member who has left the server, only relevant if ownership is enabled |
|!tag sub | replace s | tagname from_string to_string | !tag sub invite discord.gg/abc123 discord.gg/xyz999 | Replaces every occurance of from_string with to_string in an already existing tag. This can be extremely useful for expired invite links, slightly outdated information, or anything else that allows you to systematically correct your mistakes. |
|!tag list | !commands !taglist | -- | -- | Lists all of the tags on the server |