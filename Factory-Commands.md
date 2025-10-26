 # Factory Commands 
 _Built-in commands of the 'Geist des Waldes' Disord/Twitch Bot._ 

 ## admin 

 ### !admin discord GetDefaultTextChannel | ⏳ 0s | 💰 0 

 _Gets the bots currently set default discord text channel._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin discord GetDefaultVoiceChannel | ⏳ 0s | 💰 0 

 _Gets the bots currently set default discord voice channel._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin discord SetDefaultTextChannel | ⏳ 0s | 💰 0 

 _Sets the bots default discord text channel._ 

Parameters: 
 1.   **ITextChannel**  textChannel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin discord SetDefaultVoiceChannel | ⏳ 0s | 💰 0 

 _Sets the bots default discord voice channel._ 

Parameters: 
 1.   **IVoiceChannel**  voiceChannel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin general GetCommandCooldown | ⏳ 0s | 💰 0 

 _Gets the currently set command cooldown._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin general GetCommandPrefix | ⏳ 0s | 💰 0 

 _Gets the currently set command prefix._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin general GetPollPrefix | ⏳ 0s | 💰 0 

 _Gets the currently set poll vote prefix._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin general SetCommandCooldown | ⏳ 0s | 💰 0 

 _Sets command cooldown for users in seconds._ 

Parameters: 
 1.   **Double**  seconds


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin general SetCommandPrefix | ⏳ 0s | 💰 0 

 _Sets the command prefix to the specified character._ 

Parameters: 
 1.   **Char**  prefix


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin general SetPollPrefix | ⏳ 0s | 💰 0 

 _Sets the poll vote prefix to the specified character._ 

Parameters: 
 1.   **Char**  prefix


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin Restart | ⏳ 0s | 💰 0 

 _Restarts the server._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch actions AddIntervalAction | ⏳ 0s | 💰 0 

 _Adds livestream interval action._ 

Parameters: 
 1.   **String**  name
 1.   **String[]**  commandsToExecute ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch actions GetIntervalAction | ⏳ 0s | 💰 0 

 _Gets livestream interval action._ 

Parameters: 
 1.  [Optional]  **String**  name


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch actions RemoveIntervalAction | ⏳ 0s | 💰 0 

 _Removes livestream interval action._ 

Parameters: 
 1.   **String**  name


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch actions ShuffleActions | ⏳ 0s | 💰 0 

 _Randomizes action order._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch actions SortActionsByName | ⏳ 0s | 💰 0 

 _Sorts action order by name._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch alerts GetFollowAlertCooldown | ⏳ 0s | 💰 0 

 _Gets currently set cooldown for the follow alert in minutes._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch alerts SetFollowAlertCooldown | ⏳ 0s | 💰 0 

 _Sets cooldown for the follow alert in minutes._ 

Parameters: 
 1.   **Int32**  minutes


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch GetTwitchChannelId | ⏳ 0s | 💰 0 

 _Gets the currently set Twitch Message Channel Id._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch GetTwitchChannelName | ⏳ 0s | 💰 0 

 _Gets the currently set twitch channel to which the bot should join._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch livestream GetActionIntervalMinMessages | ⏳ 0s | 💰 0 

 _Gets minimum required chat messages between livestream actions._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch livestream GetActionIntervalMinMinutes | ⏳ 0s | 💰 0 

 _Gets minimum required minutes between livestream actions._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch livestream GetLivestreamOneShotWindow | ⏳ 0s | 💰 0 

 _Gets currently set time window (minutes) in which the one shot events for livestreams can be triggered._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch livestream SetActionIntervalMinMessages | ⏳ 0s | 💰 0 

 _Sets minimum required chat messages between livestream actions._ 

Parameters: 
 1.   **Int32**  messages


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch livestream SetActionIntervalMinMinutes | ⏳ 0s | 💰 0 

 _Sets minimum required minutes between livestream actions._ 

Parameters: 
 1.   **Int32**  minutes


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch livestream SetLivestreamOneShotWindow | ⏳ 0s | 💰 0 

 _Sets time window (minutes) in which the one shot events for livestreams can be triggered._ 

Parameters: 
 1.   **Int32**  minutes


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch points GetActiveChatterWindow | ⏳ 0s | 💰 0 

 _Gets currently set time window (minutes) in which user has to chat in order to be active._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch points GetBonusPoints | ⏳ 0s | 💰 0 

 _Gets currently set bonus points for active chatters._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch points GetPointsPerMonitorInterval | ⏳ 0s | 💰 0 

 _Gets currently set twitch points a viewer gets each monitor interval._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch points SetActiveChatterWindow | ⏳ 0s | 💰 0 

 _Sets time window (minutes) in which user has to chat in order to be active._ 

Parameters: 
 1.   **Int32**  minutes


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch points SetBonusPoints | ⏳ 0s | 💰 0 

 _Sets bonus points for active chatters._ 

Parameters: 
 1.   **Int32**  points


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch points SetPointsPerMonitorInterval | ⏳ 0s | 💰 0 

 _Sets twitch points a viewer gets each monitor interval._ 

Parameters: 
 1.   **Int32**  points


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch ResetTwitchChannelId | ⏳ 0s | 💰 0 

 _Generates a new Twitch Message Channel Id. (Breaks events that reference the current id!)_ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !admin twitch SetTwitchChannelName | ⏳ 0s | 💰 0 

 _Sets the twitch channel to which the bot should join._ 

Parameters: 
 1.   **String**  channelName


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ## Announcement 

 ### !Announcement | ⏳ 0s | 💰 0 

 _Sends a twitch announcement._ 

Parameters: 
 1.   **String**  message
 1.  [Optional]  **TwitchAnnouncementColorOption**  color ( _(Primary=0, Blue=1, Green=2, Orange=3, Purple=4)_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## audio 

 ### !audio join | ⏳ 0s | 💰 0 

 _Lets the bot join a voice channel._ 

Parameters: 
 1.  [Optional]  **IVoiceChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !audio leave | ⏳ 0s | 💰 0 

 _Lets the bot leave the current voice channel._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !audio play | ⏳ 0s | 💰 0 

 _Play an audio file in the joined voice channel._ 

Parameters: 
 1.   **String**  urlOrLocalPath


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !audio playRandom | ⏳ 0s | 💰 0 

 _Plays a random audiofile in the joined voice channel._ 

Parameters: 
 1.   **String[]**  audioFiles ( _(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## birthday::birthdays 

 ### !birthday::birthdays add | ⏳ 0s | 💰 0 

 _Adds user's birthday to the calendar._ 

Parameters: 
 1.   **DateTime**  date


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !birthday::birthdays add | ⏳ 0s | 💰 0 

 _Adds birthday entry for provided user._ 

Parameters: 
 1.   **IUser**  user
 1.   **DateTime**  date


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !birthday::birthdays callback get | ⏳ 0s | 💰 0 

 _Gets provided birthday callback._ 

Parameters: 
 1.   **BehaviourAction**  behaviourType ( _(StartCallback=0, EndCallback=1)_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !birthday::birthdays callback set | ⏳ 0s | 💰 0 

 _Sets provided birthday callback._ 

Parameters: 
 1.   **BehaviourAction**  behaviourType ( _(StartCallback=0, EndCallback=1)_ )
 1.   **String[]**  commands ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !birthday::birthdays callback test | ⏳ 0s | 💰 0 

 _Excecutes provided birthday callback._ 

Parameters: 
 1.   **BehaviourAction**  behaviourType ( _(StartCallback=0, EndCallback=1)_ )
 1.  [Optional]  **String[]**  additionalParameters ( _(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !birthday::birthdays get | ⏳ 0s | 💰 0 

 _Gets birthday entry for user._ 

Parameters: 
 1.  [Optional]  **IUser**  user


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !birthday::birthdays next | ⏳ 0s | 💰 0 

 _Lists upcoming birthday(s)._ 

Parameters: 
 1.  [Optional]  **Int32**  entries


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !birthday::birthdays remove | ⏳ 0s | 💰 0 

 _Removes user's birthday from the calendar._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !birthday::birthdays remove | ⏳ 0s | 💰 0 

 _Removes birthday entry of provided user._ 

Parameters: 
 1.   **IUser**  user


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ## callback::callbacks 

 ### !callback::callbacks discord clear | ⏳ 0s | 💰 0 

 _Clears set callback action!_ 

Parameters: 
 1.   **DiscordCallbackTypes**  callbackType ( _(OnClientReady=0, OnUserJoinedGuild=1)_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks discord get | ⏳ 0s | 💰 0 

 _Shows currently set callback action._ 

Parameters: 
 1.   **DiscordCallbackTypes**  callbackType ( _(OnClientReady=0, OnUserJoinedGuild=1)_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks discord set | ⏳ 0s | 💰 0 

 _Sets new callback action, overwriting the current action!_ 

Parameters: 
 1.   **DiscordCallbackTypes**  callbackType ( _(OnClientReady=0, OnUserJoinedGuild=1)_ )
 1.   **String[]**  commands ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks discord SetChannel | ⏳ 0s | 💰 0 

 _Changes channel of existing callback._ 

Parameters: 
 1.   **DiscordCallbackTypes**  callbackType ( _(OnClientReady=0, OnUserJoinedGuild=1)_ )
 1.   **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks discord SetEmbed | ⏳ 0s | 💰 0 

 _Should callback messages be embedded?_ 

Parameters: 
 1.   **DiscordCallbackTypes**  callbackType ( _(OnClientReady=0, OnUserJoinedGuild=1)_ )
 1.   **Boolean**  embed


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks discord test | ⏳ 0s | 💰 0 

 _Tests execution of the given callback._ 

Parameters: 
 1.   **DiscordCallbackTypes**  callbackType ( _(OnClientReady=0, OnUserJoinedGuild=1)_ )
 1.  [Optional]  **String[]**  additionalParameters ( _(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks twitch clear | ⏳ 0s | 💰 0 

 _Clears set callback action!_ 

Parameters: 
 1.   **TwitchCallbackTypes**  callbackType ( _(OnStreamStart=0, OnStreamUpdate=1, OnStreamEnd=2, OnFollow=3, OnUserIntro=4, OnStreamStartOneShot=5, OnStreamEndOneShot=6, OnRaid=7)_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks twitch get | ⏳ 0s | 💰 0 

 _Shows currently set callback action._ 

Parameters: 
 1.   **TwitchCallbackTypes**  callbackType ( _(OnStreamStart=0, OnStreamUpdate=1, OnStreamEnd=2, OnFollow=3, OnUserIntro=4, OnStreamStartOneShot=5, OnStreamEndOneShot=6, OnRaid=7)_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks twitch set | ⏳ 0s | 💰 0 

 _Sets new callback action, overwriting the current action!_ 

Parameters: 
 1.   **TwitchCallbackTypes**  callbackType ( _(OnStreamStart=0, OnStreamUpdate=1, OnStreamEnd=2, OnFollow=3, OnUserIntro=4, OnStreamStartOneShot=5, OnStreamEndOneShot=6, OnRaid=7)_ )
 1.   **String[]**  commands ( _(e.g. "a;b;c;d")_ )
 1.   **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks twitch SetChannel | ⏳ 0s | 💰 0 

 _Changes channel of existing callback._ 

Parameters: 
 1.   **TwitchCallbackTypes**  callbackType ( _(OnStreamStart=0, OnStreamUpdate=1, OnStreamEnd=2, OnFollow=3, OnUserIntro=4, OnStreamStartOneShot=5, OnStreamEndOneShot=6, OnRaid=7)_ )
 1.   **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks twitch SetEmbed | ⏳ 0s | 💰 0 

 _Should callback messages be embedded?_ 

Parameters: 
 1.   **TwitchCallbackTypes**  callbackType ( _(OnStreamStart=0, OnStreamUpdate=1, OnStreamEnd=2, OnFollow=3, OnUserIntro=4, OnStreamStartOneShot=5, OnStreamEndOneShot=6, OnRaid=7)_ )
 1.   **Boolean**  embed


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !callback::callbacks twitch test | ⏳ 0s | 💰 0 

 _Tests execution of the given callback._ 

Parameters: 
 1.   **TwitchCallbackTypes**  callbackType ( _(OnStreamStart=0, OnStreamUpdate=1, OnStreamEnd=2, OnFollow=3, OnUserIntro=4, OnStreamStartOneShot=5, OnStreamEndOneShot=6, OnRaid=7)_ )
 1.  [Optional]  **String[]**  additionalParameters ( _(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## category::categories 

 ### !category::categories | ⏳ 0s | 💰 0 

 _Lists existing categories._ 

Parameters: 
 1.  [Optional]  **String**  categoryName ( _Category Name_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower


 ### !category::categories add | ⏳ 0s | 💰 0 

 _Creates a new category._ 

Parameters: 
 1.   **String**  categoryName ( _The name of the category_ )
 1.  [Optional]  **Single**  cooldown ( _Cooldown in Seconds_ )
 1.  [Optional]  **Int32**  fee


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !category::categories lock | ⏳ 0s | 💰 0 

 _(Un-/locks a category, blocking it from execution._ 

Parameters: 
 1.   **String**  categoryName ( _The name of the category_ )
 1.   **Boolean**  categoryLocked


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !category::categories remove | ⏳ 0s | 💰 0 

 _Deletes an existing category._ 

Parameters: 
 1.   **String**  categoryName ( _The name of the category_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !category::categories SetCooldown | ⏳ 0s | 💰 0 

 _Edits an existing category._ 

Parameters: 
 1.   **String**  categoryName ( _The name of the category_ )
 1.   **Single**  cooldown ( _New Cooldown in Seconds_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !category::categories SetFee | ⏳ 0s | 💰 0 

 _Edits an existing category._ 

Parameters: 
 1.   **String**  categoryName ( _The name of the category_ )
 1.   **Int32**  fee ( _New Fee_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ## channel::channels 

 ### !channel::channels SetName | ⏳ 0s | 💰 0 

 _Sets Discord Text/Voice Channel Name._ 

Parameters: 
 1.   **UInt64**  channelId ( _The affected channel id._ )
 1.   **String**  newName ( _The new channel name._ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !channel::channels SetTopic | ⏳ 0s | 💰 0 

 _Sets Discord Text Channel Topic._ 

Parameters: 
 1.   **UInt64**  channelId ( _The affected channel Id._ )
 1.   **String**  newTopic ( _The new channel topic._ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## command::commands 

 ### !command::commands | ⏳ 0s | 💰 0 

 _Lists existing custom commands._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot


 ### !command::commands add | ⏳ 0s | 💰 0 

 _Creates a new command._ 

Parameters: 
 1.   **String**  commandName
 1.   **String[]**  commands ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **String**  category ( _Category_ )
 1.  [Optional]  **Boolean**  embed ( _Embed on execution?_ )
 1.  [Optional]  **Single**  cooldown ( _Cooldown in Seconds_ )
 1.  [Optional]  **Int32**  fee ( _Price_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !command::commands remove | ⏳ 0s | 💰 0 

 _Removes an existing command._ 

Parameters: 
 1.   **String**  commandName


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !command::commands SetActions | ⏳ 0s | 💰 0 

 _Edits actions of custom command._ 

Parameters: 
 1.   **String**  commandName
 1.  [Optional]  **String[]**  commands ( _New actions(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !command::commands SetCategory | ⏳ 0s | 💰 0 

 _Adds or removes category to/from custom command._ 

Parameters: 
 1.   **String**  commandName
 1.   **String**  categoryName ( _Category_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !command::commands SetCooldown | ⏳ 0s | 💰 0 

 _Edits an existing cooldown of custom command._ 

Parameters: 
 1.   **String**  commandName
 1.   **Single**  cooldown ( _New Cooldown in Seconds_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !command::commands SetEmbed | ⏳ 0s | 💰 0 

 _Whether this command should be embedded on execution._ 

Parameters: 
 1.   **String**  commandName
 1.   **Boolean**  embed ( _Use embedding?_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !command::commands SetFee | ⏳ 0s | 💰 0 

 _Edits an existing cooldown of custom command._ 

Parameters: 
 1.   **String**  commandName
 1.   **Int32**  fee ( _New Fee_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !command::commands SetShowInfo | ⏳ 0s | 💰 0 

 _Whether this command should be embedded on execution._ 

Parameters: 
 1.   **String**  commandName
 1.   **Boolean**  showInfo ( _Show Command info?_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ## counter::counters 

 ### !counter::counters | ⏳ 0s | 💰 0 

 _Lists existing counters._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot


 ### !counter::counters add | ⏳ 0s | 💰 0 

 _Creates a new counter._ 

Parameters: 
 1.   **String**  counterName ( _The name of the counter_ )
 1.  [Optional]  **String**  counterText ( _Text to embedd the counter into. e.g. "I ate {x} fish, today!"_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !counter::counters edit | ⏳ 0s | 💰 0 

 _Edits existing counter description._ 

Parameters: 
 1.   **String**  counterName ( _The name of the counter_ )
 1.   **String**  newDescription ( _The new description._ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !counter::counters remove | ⏳ 0s | 💰 0 

 _Removes an existing counter._ 

Parameters: 
 1.   **String**  counterName ( _The name of the counter_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !counter::counters set | ⏳ 0s | 💰 0 

 _Sets existing counter to value._ 

Parameters: 
 1.   **String**  counterName ( _The name of the counter_ )
 1.   **Int32**  counterValue ( _The value the counter will be set to._ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 1D, 0h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ## echo 

 ### !echo | ⏳ 0s | 💰 0 

 _Repeats a message._ 

Parameters: 
 1.   **String**  textToEcho ( _The text to repeat._ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## echoFooter 

 ### !echoFooter | ⏳ 0s | 💰 0 

 _Repeats Message as a footer._ 

Parameters: 
 1.   **String**  textToEcho ( _The text to repeat._ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## echoTitle 

 ### !echoTitle | ⏳ 0s | 💰 0 

 _Repeats Message as a Title._ 

Parameters: 
 1.   **String**  textToEcho ( _The text to repeat._ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## event::events 

 ### !event::events | ⏳ 0s | 💰 0 

 _Lists action events by name._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !event::events add | ⏳ 0s | 💰 0 

 _Schedules a new action event._ 

Parameters: 
 1.   **RepetitionOption**  repeat ( _Repetition Option(Once=0, Daily=1, Weekly=2, Monthly=3, Yearly=4, Minutely=5, Hourly=6)_ )
 1.   **DateTime**  executeAt ( _That date the event is being executed._ )
 1.   **String**  eventTitle ( _The event name._ )
 1.   **String[]**  commands ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !event::events addTimer | ⏳ 0s | 💰 0 

 _Schedules a new timer event._ 

Parameters: 
 1.   **Single**  durationInSeconds ( _Duration in seconds._ )
 1.   **String**  name ( _The timer name._ )
 1.   **String[]**  commands ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !event::events get | ⏳ 0s | 💰 0 

 _Gets action event info by name._ 

Parameters: 
 1.   **String**  eventName


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !event::events remove | ⏳ 0s | 💰 0 

 _Removes an action event from the schedule._ 

Parameters: 
 1.   **String**  eventName


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !event::events set | ⏳ 0s | 💰 0 

 _Sets action event infos by name._ 

Parameters: 
 1.   **String**  eventName
 1.   **DateTime**  newDate


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## flickr 

 ### !flickr | ⏳ 0s | 💰 0 

 _Gets a picture with a certain keyword from flickr._ 

Parameters: 
 1.   **String**  keyword


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## followtime 

 ### !followtime | ⏳ 0s | 💰 0 

 _Prints time the user has followed the channel._ 

Parameters: 
 1.  [Optional]  **IUser**  user


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## help 

 ### !help | ⏳ 0s | 💰 0 

 _Lists available commands._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !help | ⏳ 0s | 💰 0 

 _Lists detailed info for given command or group._ 

Parameters: 
 1.   **String**  commandName


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## holiday::holidays 

 ### !holiday::holidays behaviour::behaviours | ⏳ 0s | 💰 0 

Parameters: 
 1.  [Optional]  **Int32**  maxEntries


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !holiday::holidays behaviour::behaviours get | ⏳ 0s | 💰 0 

 _Gets holiday behaviour set for provided holiday._ 

Parameters: 
 1.   **String**  holidayName ( _Name of the holiday_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !holiday::holidays behaviour::behaviours remove | ⏳ 0s | 💰 0 

 _Removes holiday behaviour of provided holiday._ 

Parameters: 
 1.   **String**  holidayName ( _Name of the holiday_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !holiday::holidays behaviour::behaviours set | ⏳ 0s | 💰 0 

 _Sets holiday behaviour for provided holiday._ 

Parameters: 
 1.   **String**  holidayName ( _Name of the holiday_ )
 1.   **BehaviourAction**  behaviourType ( _(StartCallback=0, EndCallback=1)_ )
 1.   **String[]**  commands ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !holiday::holidays is | ⏳ 0s | 💰 0 

 _Is the provided day a holiday?_ 

Parameters: 
 1.  [Optional]  **String**  day ( _Default is today._ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !holiday::holidays next | ⏳ 0s | 💰 0 

 _Get the upcoming holiday._ 

Parameters: 
 1.  [Optional]  **Int32**  entries


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## jointime 

 ### !jointime | ⏳ 0s | 💰 0 

 _Prints time user has been part of the guild._ 

Parameters: 
 1.  [Optional]  **SocketUser**  user


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## layout::layouts 

 ### !layout::layouts channel::channels add | ⏳ 0s | 💰 0 

 _Adds channel layout to an existing template._ 

Parameters: 
 1.   **String**  name ( _Name of existing template_ )
 1.   **String[]**  channelIds ( _ChannelId Array(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts channel::channels get | ⏳ 0s | 💰 0 

 _Gets channel layout of an existing template._ 

Parameters: 
 1.   **String**  name ( _Name of existing template_ )
 1.   **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts channel::channels list | ⏳ 0s | 💰 0 

 _Lists set channels of existing layout template._ 

Parameters: 
 1.   **String**  name ( _Name of existing template_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts channel::channels map::maps add | ⏳ 0s | 💰 0 

 _Adds a map to a channel in an existing template._ 

Parameters: 
 1.   **String**  name ( _Name of existing template_ )
 1.   **String**  channelId ( _ChannelId_ )
 1.   **LayoutTargetOption**  layoutTarget ( _(ChannelName=0, ChannelTopic=1)_ )
 1.   **IndexValuePair[]**  maps ( _{index|value}(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts channel::channels map::maps get | ⏳ 0s | 💰 0 

 _Gets a map of a channel in an existing template._ 

Parameters: 
 1.   **String**  name ( _Name of existing template_ )
 1.   **String**  channelId ( _ChannelId_ )
 1.   **LayoutTargetOption**  layoutTarget ( _(ChannelName=0, ChannelTopic=1)_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts channel::channels map::maps remove | ⏳ 0s | 💰 0 

 _Removes a map from a channel in an existing template._ 

Parameters: 
 1.   **String**  name ( _Name of existing template_ )
 1.   **String**  channelId ( _ChannelId_ )
 1.   **LayoutTargetOption**  layoutTarget ( _(ChannelName=0, ChannelTopic=1)_ )
 1.   **IndexValuePair[]**  maps ( _{index|value}(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts channel::channels remove | ⏳ 0s | 💰 0 

 _Removes channel layout from an existing template._ 

Parameters: 
 1.   **String**  name ( _Name of existing template_ )
 1.   **IChannel**  channel


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts template::templates | ⏳ 0s | 💰 0 

 _Lists all existing layout templates._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts template::templates active | ⏳ 0s | 💰 0 

 _Gets the currently active template._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts template::templates apply | ⏳ 0s | 💰 0 

 _Applies provided layout._ 

Parameters: 
 1.   **String**  name ( _Name of the template_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts template::templates create | ⏳ 0s | 💰 0 

 _Creates new layout template._ 

Parameters: 
 1.   **String**  name ( _Name of the template_ )
 1.  [Optional]  **Boolean**  autofillChannels


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts template::templates get | ⏳ 0s | 💰 0 

 _Gets layout template._ 

Parameters: 
 1.   **String**  name ( _Name of the template_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts template::templates remove | ⏳ 0s | 💰 0 

 _Removes layout template._ 

Parameters: 
 1.   **String**  name ( _Name of the template_ )


Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !layout::layouts template::templates revert | ⏳ 0s | 💰 0 

 _Reverts currently active template._ 

Parameters: 
 \- 

Preconditions: 
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## point::points 

 ### !point::points | ⏳ 0s | 💰 0 

 _Prints the amount of currency a user has._ 

Parameters: 
 \- 

Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !point::points add | ⏳ 0s | 💰 0 

 _Adds currency to a User._ 

Parameters: 
 1.   **Int32**  amount
 1.  [Optional]  **IUser**  targetUser


Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !point::points ClearMessage | ⏳ 0s | 💰 0 

 _Resets 'ToString' - Message._ 

Parameters: 
 1.   **ToStringType**  type ( _(Points=0, NotEnough=1, Transfer=2)_ )


Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !point::points get | ⏳ 0s | 💰 0 

 _Prints the amount of currency a specified user has._ 

Parameters: 
 1.   **IUser**  user


Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !point::points GetMessage | ⏳ 0s | 💰 0 

 _Returns 'ToString' - Message._ 

Parameters: 
 1.   **ToStringType**  type ( _(Points=0, NotEnough=1, Transfer=2)_ )


Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !point::points remove | ⏳ 0s | 💰 0 

 _Removes currency from a User._ 

Parameters: 
 1.   **Int32**  amount
 1.  [Optional]  **IUser**  targetUser


Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !point::points SetMessage | ⏳ 0s | 💰 0 

 _Sets 'ToString' - Message._ 

Parameters: 
 1.   **ToStringType**  type ( _(Points=0, NotEnough=1, Transfer=2)_ )
 1.   **String**  toStringMessage


Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !point::points transfer | ⏳ 0s | 💰 0 

 _Transfers an amount of currency to another user._ 

Parameters: 
 1.   **Int32**  amount
 1.   **IUser**  targetUser


Preconditions: 
 1.  GeistDesWaldes.Attributes.RequireForestUser
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## poll::polls 

 ### !poll::polls | ⏳ 0s | 💰 0 

 _Lists running polls._ 

Parameters: 
 1.  [Optional]  **String**  name
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !poll::polls start | ⏳ 0s | 💰 0 

 _Starts a new poll._ 

Parameters: 
 1.   **String**  name
 1.   **String**  description
 1.   **String[]**  voteOptions ( _(e.g. "a;b;c;d")_ )
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !poll::polls stop | ⏳ 0s | 💰 0 

 _Stops a running poll._ 

Parameters: 
 1.   **String**  name
 1.  [Optional]  **IChannel**  channel


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !poll::polls vote | ⏳ 0s | 💰 0 

 _Dummy Method for Vote Permission Check_ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## quote::quotes::citation::citations 

 ### !quote::quotes::citation::citations | ⏳ 0s | 💰 0 

 _Returns a random quote._ 

Parameters: 
 1.  [Optional]  **IUser**  author


Preconditions: 
 1.  Twitch Follower OR Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Bot


 ### !quote::quotes::citation::citations add | ⏳ 0s | 💰 0 

 _Adds a new quote._ 

Parameters: 
 1.   **IUser**  author
 1.   **String**  content


Preconditions: 
 1.  Twitch Follower OR Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Bot


 ### !quote::quotes::citation::citations edit | ⏳ 0s | 💰 0 

 _Edits a quote._ 

Parameters: 
 1.   **Int32**  quoteId
 1.   **String**  newContent


Preconditions: 
 1.  Twitch Follower OR Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ### !quote::quotes::citation::citations find | ⏳ 0s | 💰 0 

 _Finds a quote based on keywords._ 

Parameters: 
 1.  [Optional]  **String**  content
 1.  [Optional]  **IUser**  author
 1.  [Optional]  **Nullable`1**  date


Preconditions: 
 1.  Twitch Follower OR Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Bot


 ### !quote::quotes::citation::citations get | ⏳ 0s | 💰 0 

 _Returns a quote by ID._ 

Parameters: 
 1.   **Int32**  quoteId


Preconditions: 
 1.  Twitch Follower OR Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Bot


 ### !quote::quotes::citation::citations remove | ⏳ 0s | 💰 0 

 _Removes a quote._ 

Parameters: 
 1.   **Int32**  citationID


Preconditions: 
 1.  Twitch Follower OR Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator'


 ## random 

 ### !random | ⏳ 0s | 💰 0 

 _Prints a randomly selected parameter._ 

Parameters: 
 1.   **String[]**  parameters ( _(e.g. "a;b;c;d")_ )


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## SetWatchtime 

 ### !SetWatchtime | ⏳ 0s | 💰 0 

 _Edits watchtime of a user._ 

Parameters: 
 1.   **Double**  timeInHours
 1.  [Optional]  **IUser**  targetUser


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## Shoutout 

 ### !Shoutout | ⏳ 0s | 💰 0 

 _Sends a twitch shoutout._ 

Parameters: 
 1.   **IUser**  user


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## statistic::statistics 

 ### !statistic::statistics command::commands create | ⏳ 0s | 💰 0 

 _Adds statistic about called commands._ 

Parameters: 
 1.   **String**  name
 1.   **DateTime**  start
 1.   **DateTime**  end


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !statistic::statistics command::commands delete | ⏳ 0s | 💰 0 

 _Deletes statistic about called commands._ 

Parameters: 
 1.   **String**  name


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !statistic::statistics command::commands get | ⏳ 0s | 💰 0 

 _Get statistics for called commands._ 

Parameters: 
 1.  [Optional]  **String**  name
 1.  [Optional]  **Boolean**  includeInactive


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ### !statistic::statistics command::commands startRecording | ⏳ 0s | 💰 0 

 _Starts statistic about called commands._ 

Parameters: 
 1.   **String**  name


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ### !statistic::statistics command::commands stopRecording | ⏳ 0s | 💰 0 

 _Stops statistic about called commands._ 

Parameters: 
 1.   **String**  name


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## SyncStreamCalendar 

 ### !SyncStreamCalendar | ⏳ 0s | 💰 0 

 _Reads the stream calendar and writes it to the respective discord channel._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot
 1.  User Permission: 'Administrator' OR User Permission: 'ManageChannels' OR Twitch Badge: 'Broadcaster | Moderator' OR Bot


 ## today 

 ### !today | ⏳ 0s | 💰 0 

 _Prints a random event that happened on this day._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## until 

 ### !until | ⏳ 0s | 💰 0 

 _Returns the time until a certain date is reached._ 

Parameters: 
 1.   **DateTime**  inputDate


Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## uptime 

 ### !uptime | ⏳ 0s | 💰 0 

 _Prints time the stream has been online._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


 ## watchtime 

 ### !watchtime | ⏳ 0s | 💰 0 

 _Prints the summed up time a user has watched._ 

Parameters: 
 \- 

Preconditions: 
 1.  Time Joined: '0Y, 0M, 0D, 1h, 0m, 0s' OR Twitch Follower OR Bot


