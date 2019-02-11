# GOOGLE LINKS HERE FOR SOME REASON
# GO TO https://docs.carl.gg/roles/reaction-roles FOR NEW DOCS AND https://carl.gg FOR THE DASHBOARD

You add roles to yourself by clicking on the reactions, you need manage server to make the reaction message and both you and the bot has to be able to assign the roles (it will warn you about this while creating it)

To remove a bot message, simply delete the message like you would delete any other message, it's handled by the bot automatically.

Each role can only be assigned once per server.

|Name|Aliases   |Args   |Example   |Usage
|---|---|---|---|---|
|**!rr make**| setup| --|--|Starts the interactive setup to get you started with reaction roles|
|rr show| display| --| --| Shows the emoji-role pairs and their associated message id, useful for rr add|
|**!rr edit**| --| message_id title \| description |!rr edit 23094823094823490 Games \| Click on the games you want to be notified by|Edits the title and description, works like it does in the make command|
|**!rr remove**| rm del| role|!rr remove fortnite|Removes an emoji-reaction pair from the specified bot message (and more importantly, from the database)|
|**!rr move** | -- | base_id target_id | !rr move 493018654405951488 351050906189692938 | Moves the reaction roles from one message to another. This works even if the message was purged (using the message id found in !rr show). |
|**!rr clear** | -- | [msg_id] | !rr clear 12343323615155 | If you specify a message id, it removes all the roles from the message, if you don't, it will remove **all** reaction roles from the server. |
|**!rr add**| create| message_id emoji role|!rr add 1238901239812 :angel: pure|Adds the emoji-role pair to the message and the database. **NOTE:** This message id can belong to other people than carlbot, and the same emoji can be used for different messages for different roles (useful for regional roles)|
|**!rr color**|colour|message_id color|!rr color #00ee28|Changes the accent color of the specified  bot message|
|**!rr addmany** |-- | message_id emoji role... | !rr addmany 1238901239812 :angel: pure :poop: fortnite :grin: league of legends | **SEPARATE EACH EMOJI-ROLE PAIR WITH A NEWLINE** Works like **!rr add** except it adds more than one role at a time |
|**!rr unique** | -- | message_id | !rr unique 123817349589 | Marks a message as 'unique' meaning a member can only claim one role from this message at a time, this works per message. Automatically removes the old reactions for you|
|**!rr link** | -- | base_message_id linked_message_id | !rr link 2389742349827 1239179273791283 | By linking two messages together, only one role from either message can be self-assigned. If you have 30 color roles for instance, linking the two messages together (since the limit is 20/message) allows a smooth, user-friendly experience when picking up roles. More than two messages can be linked together by using the same command a second time. |
|**!rr unlink** | -- | message_id | !rr unlink 2389742349827 | This breaks apart the entire group created by `!rr link` This means if you had three messages linked together, none of them will be after using this command. |
|**!rr once** | -- | message_id | !rr once 123123123123 | With this enabled, reactions can only assign roles, not take them away. Additionally the bot automatically removes the reaction after the user reacts. This is useful for servers that want a verification reaction |
|**!rr inverse** | -- | message_id | !rr inverse 123123123123 | Works sort of like rr once, except it can only remove roles (and roles are removed when the emoji is added). This can be used for servers that automatically assign a role that you wish to remove. |
|**!rr aio** | -- | channel color "text \| description" emoji role | !rr aio #reaction eeaaee "hello there \| this is a description" :red: hello :purple: there | **SEPARATE EACH EMOJI-ROLE PAIR WITH A NEWLINE** This is meant for power users who wish to create everything with just one command. The title and description have to be enclosed in double quotes. |
|**!rr aiou** | -- | -- | -- | Works like **!rr aio** but also marks the message as unique |
|**!rr aiov** | -- | channel color "text\| description" emoji role | -- | All in one command to create a verification reaction role. |
|**!rr aioi** | -- | channel color "text\| description" emoji role | -- | All in one command to create an inverse verification reaction role, i.e. one that only removes roles. |
|**!rr fixforeign** | -- | message_id | !rr fixforeign 351050906189692938 | Super niche command which can be used to have the bot react to emojis the bot doesn't have access to. One reason you might want to use this is because you want to use google's blob emojis. This command isn't required for these emojis to work, it only makes it so that the bot has its reactions added to the message. **YOU HAVE TO REACT TO THE MESSAGE WITH THE EMOJIS YOURSELF BEFORE USING THIS COMMAND**|
|**!embed** | channel color "text \| description" | !embed #announcements eeaaee Announcements | Pick up a role in #get-roles to get pinged here | Creates an embed. |

![](https://i.imgur.com/moovPZy.png)

[The fastest and most reliable unique reaction roles of any bot.](https://i.imgur.com/A7ShLfZ.mp4)

[An example of me setting up reaction roles in my personal server](https://i.imgur.com/W2KAAPa.png)