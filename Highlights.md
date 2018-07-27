## Highlights
Inspired by highlight bot, Carlbot now also does highlighting. Highlighting means you will receive a message when your keyword is said in chat. The matching is approximate and works really similarly to discord search (basically, if you search your keyword in discord search, you will find messages that would trigger the highlight, roughly speaking). It will only notify you if you haven't posted anything in chat for the past 5 minutes. Generally doesn't seem to have too many false positives.

|Name|Aliases   |Args   |Example   |Usage
|---|---|---|---|---|
|!hl add   |+   |word(s)   |!hl add carl    |Adds a word that will notify you. **IMPORTANT:** The bot tries to guess when you're aware of what's being typed and won't notify you if you've typed in the past 5 minutes, to see if your highlights work, please use `!hl match <sentence>`. Additionally, when adding a multi-word highlight, it will check for a sequence of words, not a substring.   |
|!hl match| m |Sentence | !hl match carl is cute | Tests a sentence and sees which if any words would notify you.
|!hl block   |--   |member or channel   |!hl block @Kintark#0588   |Messages sent in this channel/from this user won't notify you.   |
|!hl unblock   |--   | member or channel  | !hl unblock #general  | Unblocks the user/channel   |
|!hl show   |--   | --  | --  |  Shows your words as the bot sees them, if your words look wrong ("barri" instead of "barry" for instance) it's because of [word stemming](https://en.wikipedia.org/wiki/Stemming) |
|!hl clear   |--   | --  | --  | Removes all of your highlighted words  |
|!hl del   |--   | word  | !hl clear math  | Removes a word from your highlighted words  |