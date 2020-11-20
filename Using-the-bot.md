# Using the bot

**This guide is intended for volunteers/organisers of the Hackathon!**

### Getting started

- Make sure you've joined the Discord server through the [link on the Hub](https://hub.greatunihack.com). Once you've joined, find yourself in the member list or send a message, right-click your profile and make sure you have the appropriate `Organiser` or `Volunteer` role, otherwise you won't be able to run the commands below.

- You should right-click each teams category (e.g. `Teams 1 - 25`) in the channels list, make sure _Collapse Category_ is checked and then also click _Mark as Read_. Anytime there's new activity in one of the team channels, the team channel will appear in the list. This makes the teams channel space a lot less cluttered.

- The following commands should work in any of the channels of the Hackathon server.

- **Please don't create instant invites!** If someone needs to join the server, they should do it through the Hub.

### Muting/unmuting users + profanity

- If people use profanity in their messages, the messages are automatically deleted and the content is crossposted to the private `#moderation` channel for volunteers and organisers to review. If you deem that the sent message warrants the user being muted, you can mute them with the command below. If they use profanity in 3 separate messages in the public channels, they'll automatically be muted.
- Muted users cannot talk in public channels, but they can still speak in their team channel if they have one.
- Mention them in the `!mute` or `!unmute` command, e.g. `!mute @TestAccount`. If you are unable to mention them, then their Discord user ID will work too - e.g. `!mute 693911982923055106`

  ![mute-and-unmute](https://i.imgur.com/6kUOPTF.png?1)

### Tweets

- Tweets made from public accounts including the hashtags `#greatunihack`, `#guh`, `#greatunihack2020` or `#guh2020` will be picked up and sent to the `#twitter-staging` channel for volunteers/organisers to review.
- Tweets containing a single image will have the GreatUniHack logo added to the image - tweets with multiple images are unaffected
- To approve a tweet, react to the tweet in `#twitter-staging` under the staff category with a :+1:; it will then be posted into the public twitter channel. Alternatively, if a tweet should be rejected, react with :-1:

  ![twitter-approved](https://i.imgur.com/I3Phvr0.png?1)
  ![twitter-denied](https://i.imgur.com/OlHbkP9.png?1)

### Mentoring

The following are available for volunteers and organisers to mentor:

> - **JavaScript** - `javascript`
>- **Python** - `python`
> - **Java** - `java`
> - **HTML/CSS** - `html+css`
> - **C** - `c`
> - **C#** - `c#`
> - **C++** - `c++`
> - **Swift** - `swift`
> - **Go** - `go`
> - **Kotlin** - `kotlin`
> - **Rust** - `rust`
> - **Scala** - `scala`
> - **Ruby** - `ruby`
> - **PHP** - `php`
> - **React** - `react`
> - **Vue** - `vue`
> - **Android** - `android`

- Run the mentor command with the list of things you want to mentor, e.g. `!mentor java python`.
- Participants can get help by mentioning the role in their message, e.g. `@Rust`, if they want to ping all the mentors who have marked themselves as knowing Rust. They **should** do this in the `#get-help` channel. It's not possible to stop them from doing it in other channels unfortunately, but as much as possible it should be kept to the right channel.

![mentor](https://i.imgur.com/PZ4O6Uf.png?1)

![mentor-ping](https://i.imgur.com/DZLvZO8.png?1)

### Identifying users
- If you are running an event outside of the Discord server and want to make sure that the people attending are actually taking part in the Hackathon, you can ask them to run the `!id` command and then send you the ID they receive back. You can then validate this information with `!whois <ID>`
- They can also provide you with their Discord tag, e.g. `User#1234` (they can find this in the bottom left of the Discord screen, where you set your status).
- Run either `!id`, or if you want to get the ID of another user, `!id @user`

  ![idcmd](https://i.imgur.com/u2dDjm9.png?1)

### Validating the identity of users

- This allows you to retrieve details about a user on the server, such as their name, auth ID and team information.
- This is intended for validating users are actually taking part in the Hackathon, and to find out more account info when users are behaving particularly inappropriately to take further action (for organisers)
- This command only runs in a private channel (e.g. DM to the bot itself, or in a staff/team channel). It will not run in the public Hackathon channels.
- `!whois <@user>` or `!whois userid` or `!whois User#1234`

  ![whois](https://i.imgur.com/wipKX7o.png?1)

> You might struggle to mention the user since you will likely be running the command in a channel they aren't part of.
>
> Open Discord, go to **Settings**, **Appearance** and then scroll to the bottom and enable **Developer mode**. Now, if you right-click on a user's profile, you should see an option called **Copy ID**. The copied ID can be used in place of the mention in the message; this works for any of the commands above.
>
> e.g., `!whois @TestAccount` would be equivalent to `!whois 703301924107190311`