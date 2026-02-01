This page explains how to work with the internal User Data API.

## User Data API
Working with user data can be tricky, especially when multiple plugins attempt to update the same data at the same time. To prevent data loss, Athena caches all pending changes before applying them. Saving user data itself is not complicated, but it requires a proper understanding of the system.  
For this reason, we won’t cover the saving process in this documentation. If you want to learn how to do this safely, please create a ticket in our **Support Discord**.

ㅤ

### Fetch Data
Fetching user data with AthenaBot is super straightforward but is important to mention that please never fetch user data directly using MongoDB functions. Doing so can cause cache and database desyncs, which may lead to data loss.
To fetch user data to the following:
```js
const userDoc = await this.heart.core.database.userData.get(<guild_id>, <user_id>);
```

This function will always return the full user dataset. If no data is saved yet, it will return the default structure. To see all available properties, just log the ``userDoc`` variable and explore what you need.

ㅤ

To make working with this data even easier, you can use the following builder.

### Fetch Data - Data Builder
Athena’s API provides a dedicated class to work with cached **userData**. To create an instance for a specific user, use:  
```js
const userData = this.heart.core.database.userData.getUserDataBuilder('<user_id>');
```
That’s it! Now you’re ready to use all of the following functions:

* ``getMemberJoined():`` Returns the date the user joined the guild.  
* ``getVerifiedAt():`` Returns the timestamp of when the user got verified.  
* ``isBlacklisted():`` Checks if the user is blacklisted.  
* ``getBlacklists():`` Returns all blacklist entries of the user.  
* ``getActiveWarnings():`` Returns currently active warnings of the user.  
* ``getWarnings():`` Returns all warnings (active + expired) of the user.  
* ``getKicks():`` Returns the number of times the user has been kicked.  
* ``isBanned():`` Checks if the user is currently banned.  
* ``getBans():`` Returns the ban history of the user.  
* ``isMuted():`` Checks if the user is currently muted.  
* ``getMutes():`` Returns the mute history of the user.  
* ``getSuggestionsSubmitted():`` Returns the number of suggestions the user submitted.  
* ``getSuggestionsDealtWith():`` Returns how many of the user’s suggestions were handled.  
* ``isStaff():`` Checks if the user is staff.  
* ``getStaffRoleId():`` Returns the staff role ID assigned to the user.  
* ``getCalltime():`` Returns the total call time of the user.  
* ``getStaffStatsTicketsClosed():`` Returns the number of tickets the staff user has closed.  
* ``getStaffStatsTicketsMessageSent():`` Returns the number of messages sent in tickets by the staff user.  
* ``getStaffStatsTicketsClaimed():`` Returns the number of tickets claimed by the staff user.  
* ``getStaffStatsTicketsUnclaimed():`` Returns the number of tickets unclaimed by the staff user.  
* ``getStaffStatsApplicationsManaged():`` Returns the number of applications managed by the staff user.  
* ``getStaffStatsSuggestionsManaged():`` Returns the number of suggestions managed by the staff user.  
* ``getStaffStatsModerationKick():`` Returns the number of kicks performed by the staff user.  
* ``getStaffStatsModerationBan():`` Returns the number of bans performed by the staff user.  
* ``getStaffStatsModerationBlacklist():`` Returns the number of blacklists performed by the staff user.  
* ``getStaffStatsModerationMute():`` Returns the number of mutes performed by the staff user.  
* ``getStaffStatsModerationWarn():`` Returns the number of warnings issued by the staff user.  
* ``getStaffStatsModerationUnban():`` Returns the number of unbans performed by the staff user.  
* ``getStaffStatsModerationUnblacklist():`` Returns the number of unblacklists performed by the staff user.  
* ``getStaffStatsModerationUnwarn():`` Returns the number of warnings removed by the staff user.  
* ``getStaffStatsModerationUnmuted():`` Returns the number of unmutes performed by the staff user.  
* ``getTicketsClosed():`` Returns the number of tickets closed by the user.  
* ``getTicketsOpened():`` Returns the number of tickets opened by the user.  
* ``getTicketsMessageSent():`` Returns the number of messages the user sent in tickets.  
* ``getApplicationCooldown():`` Returns the application cooldown for the user.  
* ``getApplicationOpened():`` Returns the number of applications the user opened.  
* ``getApplicationManaged():`` Returns the number of applications managed by the user.  
* ``getTclaim():`` Returns the number of tickets claimed by the user.  
* ``getTunclaim():`` Returns the number of tickets unclaimed by the user.  
* ``getMessages():`` Returns the total number of messages sent by the user.  
* ``getMessageCooldown():`` Returns the message cooldown for the user.  
* ``getXp():`` Returns the XP (experience points) of the user.  
* ``getLevel():`` Returns the current level of the user.  
* ``getAcUsed():`` Returns the number of adventure commands used by the user.  
* ``getAcTarget():`` Returns how many adventure command targets the user had.  
* ``getAcSuccess():`` Returns the number of successful adventure commands by the user.  
* ``getGtwPlayed():`` Returns the number of “Guess the Word” games played by the user.  
* ``getGtwWon():`` Returns the number of “Guess the Word” games won by the user.  
* ``getGtwWinStreak():`` Returns the highest win streak in “Guess the Word”.  
* ``getGtwWinStreakCurrent():`` Returns the current win streak in “Guess the Word”.  
* ``getGtnPlayed():`` Returns the number of “Guess the Number” games played.  
* ``getGtnWon():`` Returns the number of “Guess the Number” games won.  
* ``getGtnWinStreak():`` Returns the highest win streak in “Guess the Number”.  
* ``getGtnWinStreakCurrent():`` Returns the current win streak in “Guess the Number”.  
* ``getRpsPlayed():`` Returns the number of Rock-Paper-Scissors games played.  
* ``getRpsWon():`` Returns the number of Rock-Paper-Scissors games won.  
* ``getRpsWinStreak():`` Returns the highest win streak in Rock-Paper-Scissors.  
* ``getRpsWinStreakCurrent():`` Returns the current win streak in Rock-Paper-Scissors.  
* ``getHigerorlowerHighscore():`` Returns the highest score in Higher or Lower.  
* ``getHigerorlowerPlayed():`` Returns the number of Higher or Lower games played.  
* ``getTriviaPlayed():`` Returns the number of Trivia games played.  
* ``getTriviaWon():`` Returns the number of Trivia games won.  
* ``getTriviaWinStreak():`` Returns the highest win streak in Trivia.  
* ``getTriviaWinStreakCurrent():`` Returns the current win streak in Trivia.  
* ``getBirthdayDay():`` Returns the user’s birthday day.  
* ``getBirthdayMonth():`` Returns the user’s birthday month.  
* ``getBirthdayPrivacy():`` Returns the privacy setting of the user’s birthday.  
* ``getBirthdaySet():`` Checks if the user has set a birthday.  
* ``getBirthdayRemove():`` Removes the user’s birthday.  
* ``getInvites():`` Returns the total number of invites the user has made.  
* ``getFakeInvites():`` Returns the number of fake invites by the user.  
* ``getFakeJoin():`` Returns the number of fake joins registered by the user.  
* ``getInvitedBy():`` Returns the inviter of the user.  
* ``getLeft():`` Returns how many times the user left the guild.  
* ``getEconomyRank():`` Returns the user’s economy rank.  
* ``getEconomyKarma():`` Returns the current karma of the user.  
* ``getEconomyKarmaTotal():`` Returns the total karma accumulated by the user.  
* ``getEconomyCoins():`` Returns the current coin balance of the user.  
* ``getEconomyCoinsTotal():`` Returns the total coins accumulated by the user.  
* ``getEconomyBank():`` Returns the bank balance of the user.  
* ``getEconomyBankLevel():`` Returns the user’s bank level.  
* ``getEconomyDaily():`` Returns the daily economy streak progress.  
* ``getEconomyDailyClaimed():`` Checks if the user claimed their daily reward.  
* ``getEconomyDailyStreak():`` Returns the user’s current daily streak.  
* ``getEconomyDailyHighestStreak():`` Returns the user’s highest daily streak.  
* ``getEconomyWeekly():`` Returns the weekly economy streak progress.  
* ``getEconomyWeeklyClaimed():`` Checks if the user claimed their weekly reward.  
* ``getEconomyWeeklyStreak():`` Returns the user’s current weekly streak.  
* ``getEconomyWeeklyHighestStreak():`` Returns the user’s highest weekly streak.  
* ``getEconomyJobFisherLevel():`` Returns the user’s Fisher job level.  
* ``getEconomyJobFisherRequirementTotal():`` Returns the total Fisher job requirements completed.  
* ``getEconomyJobFisherRequirementFailed():`` Returns the number of failed Fisher job requirements.  
* ``getEconomyJobFisherRequirementFish():`` Returns the number of fish caught by the user.  
* ``getEconomyJobFisherRequirementTrash():`` Returns the amount of trash caught by the user.  
* ``getEconomyJobFisherRequirementTreasure():`` Returns the treasures caught by the user.  
* ``getEconomyJobFisherRequirementCommon():`` Returns the common items caught by the user.  
* ``getEconomyJobFisherRequirementEpic():`` Returns the epic items caught by the user.  
* ``getEconomyJobFisherRequirementLegendary():`` Returns the legendary items caught by the user.  
* ``getEconomyBoosterList():`` Returns the list of active economy boosters.  
* ``getEconomyBoosterUsed():`` Returns the boosters already used by the user.  
* ``getEconomyBoosterCollected():`` Returns the boosters collected by the user.  
* ``getEconomyLootbox():`` Returns the number of lootboxes the user owns.  
* ``getEconomyLootboxOpened():`` Returns the number of lootboxes opened by the user.  
* ``getEconomyQuestDailySelected():`` Returns the currently selected daily quest.  
* ``getEconomyStatQuestDailyFinished():`` Returns the number of daily quests finished.  
* ``getEconomyQuestWeeklySelected():`` Returns the currently selected weekly quest.  
* ``getEconomyStatQuestWeeklyFinished():`` Returns the number of weekly quests finished.  
* ``getEconomyShopOtiPurchased():`` Returns the items purchased from the shop.  
* ``getEconomyBegUsed():`` Returns the number of times the beg command was used.  
* ``getEconomyBegSuccess():`` Returns the number of successful begs.  
* ``getEconomyRobAttempts():`` Returns the number of robbery attempts made.  
* ``getEconomyRobSuccess():`` Returns the number of successful robberies.  
* ``getEconomyRobbed():`` Returns how many times the user has been robbed.

ㅤ

### Modify Data
If you want to modify user data, it’s recommended not to use the builder. Let's consider this example:
```js
// Get User Data
const userDoc = await this.heart.core.database.userData.get(<guild_id>, <user_id>);

// Modify User Data
userDoc.calltime += Date.now() - this.data[id];

// Save User Data
this.heart.core.database.userData.save(<guild_id>, <user_id>, { calltime: userDoc.calltime });
```

The third parameter tells AthenaBot what to update. It’s an object where the keys are the property names in the user data, and the values are the updated values you want to save. This will update the cache accordingly. It's important to keep in mind that the value you provide will be set exactly as is. AthenaBot won't automatically add to it or modify it in any way, you need to do any calculations before saving the data.