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

# FAQ
## What should a staff member do? What is the main task/goal?
### 1. Player interaction
You should **always** help new people on the server as much as possible, ask them if they need help, engage with them in any way possible and just be friendly wherever possible. Also don't just try and force yourself onto them, instead ask if you can join them on their journey and give them a hand.

On survival based servers it is advised that you **do not** just pour resources on the new person as that discourages them instead of encouraging them to stay. It's basically making the progress that you're giving them meaningless as they had no chance of building up the same emotional bond to the progress as you have, so please don't do that. Furthermore you should ideally go to them and help them get started or at least talk to them in chat, engage with them, ask them small talk questions and if they want to join your town, if they want to start their own town, if they want help from you and all such questions.

On creative based servers it's obviously helpful to engage with them as well, help them with builds and give constructive feedback. Once again, do not just build them a really pretty house as they'll otherwise feel discouraged.

### 2. Moderation
The second task which is equally as important: Keep the server safe, friendly and respectful!

The following actions should be considered in this order: Ignoring, Muting, Kicking, Banning

*FYI, muting someone does not prevent them from private messaging people. This is on purpose but you might have to inform the players that they have to `/ignore <user>` to stop receiving private messages.*

If someone is breaking the rules, maybe even on purpose, you should first warn them through chat and only take action if they continue. Ideally the punishment is temporary and bans should only be used in circumstances where nothing else works. Before banning someone it's also ideal to contact a Moderator+. If nobody's around and you think it's justified to take action, you may do so. I may not agree with this statement for many things but in this case it's easier to ask for forgiveness than for permission. If you think you are preventing harm from the server or the community, just act and don't hesitate! Players can still be unbanned, actions can be reverted but if we leave a bad impression on players, that could have more consequences than banning one person.

## How do I grant or take the Builder rank?
Support+ can grant the builder rank to people by using the following command: `/promote builder <user>`

Support+ can take the builder rank from people by using the following command: `/demote builder <user>`

*Note to self: Create a command that lets you check if someone's a builder, like `/checkrank builder <user>`*

On the builders server you should only promote people that have gone through the application process and have been reviewed properly. Please never give out the builder rank without a previous application, we might otherwise have to take action against you as the builder rank is really powerful and thus treated really carefully by all of us.

On the creative server you should first make sure that someone is a builder on the builders server before also giving them the builder rank on the creative server. Unfortunately these two servers can't be synced for security reasons, I know it would make life easier but security is taken very seriously on the Meta-Union network.

Granting the builder rank on the creative server will give them the ability to claim plots in the collab world for free and it also grants access to tools such as Arceon, MetaBrushes and Axiom. Builders on creative can also trust others in the collab world, which will allow the other person to build and use their usual tools on it, trusting does not include the ability to use tools such as Arceon or MetaBrushes, that's still reserved to builders only.

# Commands
## Network Wide
### Support+
- `/ban <user> <time> [reason]`
  - Time is written like 6h for 6 hours, 30m for 30 minutes or perm for permanently.
  - Time is limited to 6 hours at most
  - A reason should always be given and describe in a few words why the action was taken!
- `/unban <user>`
  - Hopefully self-explanatory
- `/mute <user> <time> [reason]`
  - Time is written like 6h for 6 hours, 30m for 30 minutes or perm for permanently.
  - Time is limited to 6 hours at most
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
  - Example: `/blame Folas1337` shows what warnings and other punishments I've handed out recently.
- `/sc [message]`
  - Command to send a message in staff chat.
  - If no message is provided, you switch to staff chat and any message you type from then on, will go straight to staff chat.
  - You can switch back by using `/global`
- `/server <serverName>`
  - This command bypasses the queue but should only be used if necessary for some moderation reason.

### Moderator+
As a moderator all previous commands apply but ones that were time-limited for support, can be permanent for you. If no time is provided, they are permanent by default. So something like `/ban Folas1337` would ban Folas1337 permanently without even giving a reason which you shouldn't do but this is just an example.
