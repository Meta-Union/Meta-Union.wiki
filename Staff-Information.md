# Preamble
## Command Arguments
Any command arguments that are in \<pointy brackets\> are considered mandatory/required so you have to use them for the command to work at all.

Any command arguments that are in [square brackets] are considered optional/not required so can leave them out and the command will still work but potentially with another outcome than if you were using it.

Example:
`/tp <user1> [user2]` - Here user1 is mandatory, so just using `/tp` will do nothing as it's lacking a mandatory argument. However you can use `/tp Folas1337` which will teleport yourself to Folas1337. You can also use `/tp Folas1338 Folas1337` which would teleport Folas1338 to Folas1337.
So leaving user2 empty will assume that **you** want to teleport to user1 while giving two users will assume that user1 gets teleported to user2.

## Rank references
Whenever a rank is followed by a plus sign, that means the rank itself and all above it are meant.

Example 1: Support+
This means that support, moderator, admin and owner are all meant at the same time.

Example 2: Admin+
This means that admin and owner are meant at the same time.

# Most important commands
*Support members can only choose durations up to 24 hours. Moderators+ can pick any amount of time including "perm" for permanent.*
- `/mute <user> <duration> [reason]` - Example: `/mute Folas1337 6h Insulting others`
- `/kick <user>` - Kicks a user
- `/ban <user> <duration> [reason]` - Example: `/ban Folas1337 7d Constantly griefing near towns`
- `/gm 3` - Puts you into spectator mode
- `/gm 0` - Put you into survival mode
- `/tp <user>` - Teleports you to a user
- `/unmute <user>` and `/unban <user>` unmute and unban a user

# FAQ
## What should a staff member do? What is the main task/goal?
### 1. Player interaction
You should **always** help new people on the server as much as possible, ask them if they need help, engage with them in any way possible and just be friendly wherever possible. Also don't just try and force yourself onto them, instead ask if you can join them on their journey and give them a hand.

On survival based servers it is advised that you **do not** just pour resources on the new person as that discourages them instead of encouraging them to stay. It's basically making the progress that you're giving them meaningless as they had no chance of building up the same emotional bond to the progress as you have, so please don't do that. Furthermore you should ideally go to them by using `/tpa <user>` and help them get started or at least talk to them in chat, engage with them, ask them small talk questions and if they want to join your town, if they want to start their own town, if they want help from you and all such questions.

On creative based servers it's obviously helpful to engage with them as well, help them with builds and give constructive feedback. Once again, do not just build them a really pretty house as they'll otherwise feel discouraged.

### 2. Moderation
The second task which is equally as important: Keep the server safe, friendly and respectful!

The following actions should be considered in this order: Ignoring, Muting, Kicking, Banning

*FYI, muting someone does not prevent them from private messaging people. This is on purpose but you might have to inform the players that they have to `/ignore <user>` to stop receiving private messages.*

If someone is breaking the rules, maybe even on purpose, you should first warn them through chat and only take action if they continue. Ideally the punishment is temporary and bans should only be used in circumstances where nothing else works. Before banning someone it's also ideal to contact a Moderator+. If nobody's around and you think it's justified to take action, you may do so. I may not agree with this statement for many things but in this case it's easier to ask for forgiveness than for permission. If you think you are preventing harm from the server or the community, just act and don't hesitate! Players can still be unbanned, actions can be reverted but if we leave a bad impression on players, that could have more consequences than banning one person.

Some details about griefing which should mainly apply to survival but can also be used on all other servers:
- Do not proactively search for griefing and only rely on reports
- Reports can also be self-reports by which I mean that if you are witnessing it, you can tell the griefer to stop, give them a warning and then escalate from there as usual
- If someone griefed an area and nobody seems to care, we shouldn't make it a problem **but** we can manually repair the damage if we want to.
- There is no system or report plugin for griefing. Players have to report it in chat and reach out to a staff member. The reporting player is also required to go to the place where the griefing happened, so we can then go into spectator mode and teleport to them and investigate further.
- You are also **required** to tell the reporting player the name of the griefer(s). This is mainly to prevent a friend of the reporting player being warned or even (temp) banned while it was just meant jokingly.

## How do I grant or take the Builder rank?
Support+ can grant the builder rank to users by using the following command: `/promote builder <user>`

Support+ can take the builder rank from users by using the following command: `/demote builder <user>`

Support+ can check the ranks of a user by using the following command: `/checkrank <user>`

On the builders server you should only promote people that have gone through the application process and have been reviewed properly. Please never give out the builder rank without a previous application, we might otherwise have to take action against you as the builder rank is really powerful and thus treated really carefully by all of us.

On the creative server you should first make sure that someone is a builder on the builders server before also giving them the builder rank on the creative server. Unfortunately these two servers can't be synced for security reasons, I know it would make life easier but security is taken very seriously on the Meta-Union network.

Granting the builder rank on the creative server will give them the ability to claim plots in the collab world for free and it also grants access to tools such as Arceon, MetaBrushes and Axiom. Builders on creative can also trust others in the collab world, which will allow the other person to build and use their usual tools on it, trusting does not include the ability to use tools such as Arceon or MetaBrushes, that's still reserved to builders only.

# Commands and Permissions

Here you will find a list of commands you can use and where you can use them as well as special permissions that you have on each "layer" (network / all servers / specific servers)

## Network Wide

Network Wide technically means they are proxy commands, so no matter what server you are on, these commands will always work.

### Support+
- `/ban <user> <time> [reason]`
  - Time is written like 6h for 6 hours, 30m for 30 minutes or perm for permanently.
  - Time is limited to 24 hours at most
  - A reason should always be given and describe in a few words why the action was taken!
- `/unban <user>`
  - Hopefully self-explanatory
- `/mute <user> <time> [reason]`
  - Time is written like 6h for 6 hours, 30m for 30 minutes or perm for permanently.
  - Time is limited to 24 hours at most
  - A reason should always be given and describe in a few words why the action was taken!
- `/unmute <user>`
  - Yup, exactly what you are expecting...
- `/warn <user> [time] <reason>`
  - This will be shown to the player you are warning!
  - Useful command for keeping track of a player's behavior. This way we can see if someone keeps misbehaving and might need a harsher punishment.
  - Warnings are unlimited in time by default, not sure why you'd make it any shorter.
  - Time is written like 6h for 6 hours, 30m for 30 minutes or perm for permanently.
- `/kick <user> [reason]`
  - This kicks a user from the entire network but they can obviously simply reconnect.
  - A reason should always be given and describe in a few words why the action was taken!
- `/banlist`
  - Gives you a list of bans
- `/warnlist`
  - Gives you a list of warnings
- `/history <user> [page]`
  - Shows the history of a user
  - Helpful to check before warning someone, so you know how many punishments they have received previously.
  - The more punishments they have had previously, the harder the following punishment can/should be.
- `/warns <user> [page]`
  - Shows the warnings a user has received.
  - Similar things apply as with `/history`
- `/blame <user> [page]`
  - Shows the actions a user has enforced
  - Example: `/blame Folas1337` shows what warnings and other punishments Folas1337 has handed out recently.
- `/server <serverName>`
  - This command bypasses the queue but should only be used if necessary for some moderation reason.

### Moderator+

As a moderator all previous commands apply but ones that were time-limited for support, can be permanent for you. If no time is provided, they are permanent by default. So something like `/ban Folas1337` would ban Folas1337 permanently without even giving a reason which you shouldn't do but this is just an example.

## All Servers

All command and permissions mentioned here will work on all the "regular servers", as of writing this that means lobby1, survival1, creative1 and builders1!

*Lobby2 is only a backup server which is why it's not counted as a "regular server"*

### Support+

- `/sc [message]`
  - Command to send a message in staff chat.
  - If no message is provided, you switch to staff chat and any message you type from then on, will go straight to staff chat.
  - You can switch back by using `/global`
- `/spigot:tps`
  - TPS stands for "Ticks Per Second"
  - Should mainly be used to identify server lag
  - More explanation in the section below
- `mspt`
  - MSPT stands for "MilliSeconds Per Tick"
  - Same as the `/spigot:tps` command, only a little more in-depth
  - I will not give an explanation to this as it probably goes too deep into detail. If you want an explanation, you probably have to either find it yourself or ask Folas1337 ;)
- `/tp <user1> [user2]`
  - **Does not apply to survival!**
  - Teleports yourself to user1 if user2 is **not** provided
  - Teleports user1 to user2 if both arguments are provided

### Moderator+
- `/invsee <user>`
  - Allows you to see a user's inventory
  - You can not edit the inventory however, only see its contents
- `/ar now <time>`
  - Restarts the server after a certain time (in seconds)
  - Example: `/ar now 300` restarts the server in 5 minutes
- `/whitelist on`
  - This should only be used when there's something broken on a server or perhaps a dupe's become publicly known and everyone's using it. In situations like these you can turn on the whitelist.
  - Support+ can still join the server, even when they’re not on the whitelist - this is handled through permissions!
- `/whitelist off`
  - Obviously turns the whitelist off again, don't forget to do this once you have fixed what you avoided through turning on the whitelist ;)
- `/minecraft:kick <user>`
  - This kicks a user from the server you are on.
  - Normally this results in the user being kicked to lobby1, if however someone is kicked from lobby1, they get sent to lobby2.
  - This can be used if you turned on the whitelist and want to kick the people still left on the server by using `/minecraft:kick @a` which kicks all current players on the server.

## Survival Only

These commands and permissions only apply to the survival server.

### Support+
- `/detect search <monster/passive/misc/block/tile/entity/all/type>`
  - This command is good for troubleshooting lag which might come from a lot of entities.
  - It searches for the chunks with the most of whatever you have provided.
  - Support can only get a list to look at. Only Moderator+ can teleport to the locations.
  - If you know how to use it, that's great but I won't try to explain how it works in detail and you are not required to understand in general.
  - Here is an example of an output and what it looks like, if that helps: ![image](https://github.com/Meta-Union/Meta-Union/assets/39222968/64a71224-df36-426a-b1a0-8eaad16052fb)
  - More details can be found [here](https://modrinth.com/plugin/entitydetection)
- `/acinfo <user>`
  - Let's you see a user's AngelChest location
- `/co i`
  - Puts you into CoreProtect's Inspector Mode
  - Use [this link](https://modrinth.com/plugin/coreprotect) to find out how to use it and check the "How to use the inspector." section
- `/tpa <user>`
  - Allows you to request a teleportation to the user. They then have the choice to use '/tpyes' to accept or '/tpno' to deny.
- `/back`
  - Teleports you back to where you came from before you were tpa'ed.
  - Also technically is affected by any other plugin which allows for teleportation
- `/bedspawn`
  - Allows you to teleport back to your bed
  - Sends you back to spawn instead if you do not have a bed set or it is obstructed
- `/forcepvp <user> <amount of hours>`
  - Allows you to force PvP on a user for a certain amount of hours
  - Should only be used on people that misbehave as an alternative to muting or banning them
- `/pardonpvp <user>`
  - Allows the user to toggle their PvP again if it has been forced on previously with the command above

### Moderator+
> [!CAUTION]
> Only use teleportation if necessary! It is not meant for your convenience, only for moderation purposes and **NOTHING** else!

- `/gm 3`
  - Puts you into spectator mode
  - While in spectator mode, you can hit 0-9 on the keyboard and then teleport with the menu that pops up to those people.
- `/gm 0`
  - Puts you into survival mode
- `/town spawn`
  - Teleports you back to your own town's spawn
- You can teleport to locations of `/detect search ...` mentioned in the Support+ section by clicking on them

## Creative Only

These commands and permissions only apply to the creative server.

### Support+
- `/map hide`
  - With this you can hide yourself on the map
  - Pretty useful if you want to spy on what someone is doing without them knowing if they have the online map open
- `/gm <0|1|2|3>`
  - Allows you to switch gamemodes
  - 0 is survival, 1 is creative, 2 is adventure and 3 is spectator
- You have access to all WorldEdit commands, while regular users might have some small limitations here and there.

### Moderator+
- `/plot delete`
  - While standing on a plot and using this command, you will delete the current plot and everything that was on it, basically resetting it to an untouched state.
  - Very useful when you find inappropriate builds or see someone who's trying to lag the server and want to ruin their fun :) *Even though most ways of making the server lag are prevented but the nature of a sandbox game lets people have infinite options and ideas...*
- `/money give <user> <amount> [reason]`
  - Gives the user a certain amount of money (out of thin air)
  - Can be used if you want someone you trust to be able to claim some more plots
  - A reason can be stated and it will be shown to the user you are giving the money to
- `/money take <user> <amount> [reason]`
  - Takes a certain amount of money from a user
  - Can be used if you want to punish someone, for example if they used alt accounts to send themselves money
  - A reason can be stated and it will be shown to the user you are taking the money from
- `/money set <user> <amount>`
  - Sets a user's money to the given value

## Lobby only

These commands and permissions only apply to the lobby server.

### Support+

- `/discordsrv unlink <user>`
  - Please only use this if you verified the user's authenticity! Make sure you are 100% certain that the previous Minecraft user is the same as the new Minecraft user! When in doubt, do **not** unlink the user! Users should instead unlink their accounts themselves and you should only have to step in if that is not possible!
  - Unlinks the given Minecraft user from their Discord user

### Moderator+

Moderator+ currently has no special permissions in the lobby

# Technical Explanations
## TPS

If you are experiencing lag on the server and want to figure out if the server is lagging, you should first look into TPS which stands for Ticks Per Second.

Here is an example output from `/spigot:tps`:

![image](https://github.com/Meta-Union/Meta-Union/assets/39222968/9e0cb0f2-005b-49e9-8226-b6f3b9f8f497)

You can see that the output is divided into 3 different groups of TPS for the last minute, the last 5 minutes and the last 15 minutes. So for the first line we had 17.99 TPS within the last 1 minute, we had 19.53 TPS within the last 5 minutes and 19.84 TPS within the last 15 minutes. So on average the TPS seems to be going down.

If all 3 numbers are green, that means the server is experiencing little to no lag.

If the numbers are showing up yellow, it is becoming a little worrying and potentially game affecting. You then want to keep an eye on the "last minute" value.

If it is starting to show up red like in the last 2 lines of the screenshot, you should potentially get Folas1337 involved or ask the other staff members for help regarding the lag. It could also just be temporary but if it's still red after a minute, you should quite certainly get someone involved!