# GOOGLE LINKS HERE FOR SOME REASON
# GO TO https://docs.carl.gg/roles/reaction-roles FOR NEW DOCS AND https://carl.gg FOR THE DASHBOARD

|Name|Aliases   |Args   |Example   |Usage
|---|---|---|---|---|
|**!feed**   | !feeds  |--   |--   |Lists all the feeds that have been set up in the server.   |
|**!feed create**| --|name role |!feed create ffxiv final fantasy xiv|Creates a feed in the channel the command is used in with a specific name and a specific role that will be mentioned.|
|**!feed announce**| !announce| name content... | !feed announce ffxiv Hey guys, patch 1.0.12 has been released |Makes an announcement to the specified feed. |
|**!feed delete** | - del remove |name | !feed delete ffxiv | Deletes a feed. Note: This does not delete the associated role, so if you created one specifically for a feed, you need to delete it. |
|**!feed clear** | -- |-- | -- | Deletes ALL feeds from the server. |
|**!feed move** | -- | name channel | !feed move bot #announcements | Moves a feed to a specified channel. Note: You need send messages permissions in the channel you move it to.|
|**!autofeed** | !autofeeds !af | -- | -- | Lists all autofeeds set up in the server. |
|**!autofeed create**| !autofeed | role time message... | !autofeed "final fantasy xiv" 18h The servers have been reset, get out there! | Normal autofeeds (the ones created by this command) will ping the role  specified when setting them up. |
|**!autofeed silent** | -- | time message... | !autofeed silent 2 hours Vote for carlbot on discord bots! | Like a normal autofeed except it does not have a role associated with it and thus, does not ping anything. |
|**!autofeed silence** | -- | id| !autofeed silence 37 | Silences an already existing normal feed. |
|**!autofeed repeat** | -- | id duration | !autofeed repeat 13 24h | Marks an autofeed to be repeated. This keeps going until you delete the autofeed. |
|**!autofeed remove** | -- | id | !autofeed remove 77 | Removes an autofeed |
|**!autofeed clear** | -- | -- | -- | Removes ALL autofeeds. |
|**!autofeed move** | -- | id channel | !autofeed move 73 #general | Moves an autofeed to a specified channel. Note: You need send messages permissions in the channel you move it to.|

What are feeds? Feeds are a way for you to make announcements and ping a specific role without having to deal with the annoyances and potential abuse from either having a pingable role or manually toggling inbetween pingable and not. 

Automatic feeds on the other hand can be seen as group reminders, and they share a lot of functionality with reminders.
