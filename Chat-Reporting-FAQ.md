### What is chat reporting?

In [Minecraft 1.19.1](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-19-1) and up, players can report other players' chat messages to Mojang, which may result in a temporary or permanent ban from all multiplayer servers, on all versions of Minecraft: Java Edition.

Technically, "chat reportability" would be a more accurate phrase than "chat reporting", as no server [except Realms](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Related-questions-FAQ#does-mojang-monitor-my-chats) reports any chat to Mojang automatically. However, in the Minecraft community the term "chat reporting" was coined and is now better understood.

### How are reports created?

[The official help page](https://help.minecraft.net/hc/en-us/articles/7149823936781-Player-Reporting-in-Minecraft-Java-Edition) describes the steps as such:

> How to report a player in Minecraft: Java Edition
>
>  1.  Press P to bring up the Social Interactions menu while playing a multiplayer game.
>  2.  Select Report Player next to the offender.
>  3.  Click on Select Chat Messages if you are reporting a chat message. If not, choose another option.
>  4.  Click Select Report Category. Choose the best option for the situation and select Done.
>  5.  While not mandatory, you can also describe the situation to better inform us of what happened so we can take proper action on their account.
>  6.  Click Send Report when done.

### Why was it implemented?

[Minecraft: Java Edition Player Reporting FAQ](https://web.archive.org/web/20220701042334/https://help.minecraft.net/hc/en-us/articles/7317376541197) previously stated the following:

> \[...] We need to provide safeguards that will help keep all our players safe and welcome in the online environments where they play Minecraft. Player Reporting will help to keep Minecraft communities free from hate speech, bullying, harassment, sexual solicitation, and personal threats. We believe that human moderation and community guidelines are critical to reducing harmful behavior and promoting healthy Minecraft online communities.

### Why is chat reporting controversial?

Because the current implementation of it is vaguely described, sustainability is not guaranteed and ethics are questionable. [Skin/username reports have different concerns - see here](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Skin-and-username-reporting-FAQ).

* **Banned from all multiplayer** - instead of getting punished on one server, you are getting punished on all, including Realms and others' LAN servers. Maybe you just got angry and swore at someone on one server and want to go to another to relax again? Nope, you can't do that.
* **Some swearing is interpreted too strictly** - some swear words are interpreted as bannable offenses even if the players know each other and know that the other party will not get offended by it. [Read more about one user's experience from this post](https://old.reddit.com/r/Minecraft/comments/xfh3ee/suspended_from_playing_minecraft_for_swearing_in/).
* **Realms chat is constantly monitored** - [according to Our Commitment to Player Safety](https://help.minecraft.net/hc/en-us/articles/8047895358605-Our-Commitment-to-Player-Safety#h_01G95X76WR1PM97XBXDE7G25KE), Mojang/Microsoft monitors all Realms chat and will take action regardless of whether you are reported and regardless of whether the other party actually took your message seriously or not. This was not possible before they introduced chat signing and global bans.
* **Realms subscriptions don't get cancelled** - if you get banned, Mojang will not automatically [pause the subscription](https://help.minecraft.net/hc/en-us/articles/35758234749581-Cancel-a-Minecraft-Realms-Subscription-Started-on-a-Personal-Computer) of any Realms servers you own, meaning you'll continue to pay for server(s) you cannot access or control. This makes sense for short-term bans like up to a week, but any longer than that should give an explicit option at least.
* **Not sent to server admins** - sending reports to Mojang will result in different judgement and outcomes of the cases - while server admins could punish faster, with a shorter penalty, with different kinds of punishments like mutes and jails, Mojang can only choose between banning people from multiplayer entirely or not punishing them at all.
* **Report reviewers lack context** - players can select 1-4 messages, to which the system will add up to 9 messages before the selected ones - at most 40 messages in total. That is a very partial context for serious offenses as it is missing player builds, signs, books, Discord/forum messages, daily general behavior etc. In other words, it assumes the player only offends another within one hour, not for a longer period.
* **Fairness doesn't scale** - Minecraft has a huge playerbase and if lots of players play it, lots can report each other as well. How can Mojang guarantee a _fair action_ to be taken on _thousands_ of reports every day? The investigators may accidentally overlook a part of the conversation or misinterpret the intent due to words used. Compare that to a single server that has fewer players, therefore less reports and less admins needed, appeals that are dealt with faster.
* **Categories don't match server rules** - for example, there can be an adult-only server that may discuss things like world politics, alcohol and drugs freely, but when an underage player stumbles upon it, they can report others for things that are clearly allowed and intended by the server.
* **Categories are vague** - as of 1.20.2, the reason "I want to report them" was added, which implies that "being annoying" is also a possible cause of punishment.
* **Ban reasons and appeals are vague** - [while there is a way to appeal](#is-there-a-way-to-appeal-the-ban), it is not described when and how many times it will be accepted. The fact that _some_ bans are temporary is not really the solution - an unjust ban gives a bad impression of the game overall. [This issue has already been prevalent in Bedrock Edition.](https://youtu.be/kEfyaAq90kg?t=108)
* **Reports may not be sufficient** - in the case of most serious offenses (e.g. threatening, abuse, harassment), you should really feel that proper action is taken. With these reports, Mojang does not actually elaborate on [what their "appropriate actions" are](https://help.minecraft.net/hc/en-us/articles/7149823936781-Player-Reporting-in-Minecraft-Java-Edition#h_01GD13PG9R60SYNDV88FKFSHRH). They may send a player suicide prevention info for example, but there is no guarantee Mojang will contact the police for you. [Do it yourself!](#what-should-i-do-instead-when-someone-breaks-the-rules)

This is a non-exhaustive list. People have voiced more concerns in various Minecraft communities and the feedback site, search around.

### I already follow the server rules/am a nice person. Why should I care?

That is _exactly_ why you should. Previously, all you had to do was to follow the server's rules, so any actions you took were judged by the server administration.

Now, with this system, all your actions are now judged by _two_ parties: the server administration and Mojang's interpretation of [Community Standards](https://www.minecraft.net/en-us/community-standards).

Even if the server admins know your intent is positive/ethical/legal and have all the context to prove it, Mojang on the other hand has very limited context of what you _say_ and what you _meant_ by it.

### Can I be banned without anyone reporting me?

On Realms, yes. See [does Mojang monitor my chats](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Related-questions-FAQ#does-mojang-monitor-my-chats).

On public servers, no. You can be banned by server admins throughout the same server or server network, but multiplayer-wide bans as described here must still be initiated by a player reporting another player's individual messages, if the system is enabled on the server.

### Is there a way to appeal the ban?

Yes, if you [meet their criteria (see "how to submit an appeal...")](https://www.minecraft.net/en-us/community-standards#article-grid-a-be55900b0f). It is unknown how many appeals are accepted.

1. [Open the Case Review request](https://help.minecraft.net/hc/en-us/requests/new?ticket_form_id=360003469452)
2. Select "Minecraft: Java" as the game.
3. Fill the form thoroughly with all information you have
4. Submit the form
5. Wait patiently for their response

If you own a Realm, you may want to [pause your subscription](https://help.minecraft.net/hc/en-us/articles/35758234749581-Cancel-a-Minecraft-Realms-Subscription-Started-on-a-Personal-Computer) as well.

### What if I'm permanently banned?

Then you can only play singleplayer, not even LAN-worlds.

### How could Mojang improve the system?

In the best scenario, one of the following:

* Sending the reports to server admins instead of Mojang, as they have the most context to take the appropriate action
* Making the whole system opt-in (or out) as then only the servers that need this help would enable it
* Implementing the system only on Realms or other Mojang-partnering servers
* Not implementing the system at all because there are enough moderation tools built already

If core changes to the system will not be made, Mojang could still improve its communication about the feature in-game and on help pages:

* Make it clear that reports are sent to Mojang instead of server admins
* Add a clear, yet unobtrusive indicator that shows whether the system is in place or not for given server
  * Current vanilla indicators are small and per chat line which are easy to miss or unwillingly ignore; the warning toast is annoying and technically easy to disable.
* Be very clear and truthful about the system in help pages
* Use less cryptic terminology in errors related to the system
* Write a technical overview about the system's working so that users inclined would be able to read it from the official source

That said, credit where credit due: [several technical issues have been fixed since 1.19.3 already](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/History-of-player-reporting), which made the experience smoother for users who do not prefer the system.

This is a non-exhaustive list. People have posted more ideas in various Minecraft communities and the feedback site, search around.

### What should I do instead when someone breaks the rules?

Do what you always did.

* If a user is being annoying, hide their messages by clicking the chat icon near the username in Social Interactions or, in some servers, `/ignore (username)`.
* If a user has broken the rules of the server, report it to server administration. This is usually done by `/report`, `/helpop`, server forum or Discord.
* If a user is talking about committing suicide, talk to them and [give local help resources](https://en.wikipedia.org/wiki/List_of_suicide_crisis_lines).
* If a user is doing or threatening illegal actions, report it to server admins and local police. Provide them with as much context as possible, including screenshots.

### How does this affect Realms?

See [does Mojang monitor my chats](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Related-questions-FAQ#does-mojang-monitor-my-chats).

### Was player reporting possible at all before 1.19.1?

Yes, [Mojang has had a web form for it](https://help.minecraft.net/hc/en-us/requests/new?ticket_form_id=4416074743565), that still exists.

But it wasn't really an issue in the same way, because:

* few people knew about it (higher chances of actual reports instead of jokes/bullying)
* chat messages were not verifiable to be sent by the username next to them
* ban system itself did not exist

Therefore, it is unknown, how chat reports in the form were or are handled. Usernames and skins were/are probably handled [as in the newly introduced system](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Skin-and-username-reporting-FAQ).

### Where can I learn more about it?

#### Explanatory videos

* [Explanation as of 1.19.3 by Aizistral](https://youtu.be/48H5nMQ_8Yg?t=79) (\~7 min)
* [_Written_ technical explanation as of 1.19.3 by Aizistral](https://gist.github.com/Aizistral/61553d6d76b998da9a52afd49c9ead76#the-absolute-state-of-chat-reporting) (\~33 min)
* [Explanation as of 1.19.2 by AntVenom](https://youtu.be/IKgucpgVraY) (\~20 min)
* [Explanation as of 1.19.1-rc.1 by FitMC](https://youtu.be/rdoFUhd0EkI) (\~10 min)
* [Timeline of events as of 1.19.1-rc.1 by TheMisterEpic](https://youtu.be/kEfyaAq90kg) (\~14 min)
* [Technical explanation as of 1.19.2 by Aizistral](https://youtu.be/DobmW1ZUcbQ?t=10) (\~48 min)
* [Clearing some misconceptions for 1.19.2 by Aizistral](https://youtu.be/bF_37BrWBSM?t=87) (\~22 min)

All videos are suitable for describing the interactions and ethical concerns, but for technical details only videos about 1.19.3 and later versions are still relevant. Aizistral is the developer of [No Chat Reports](https://www.curseforge.com/minecraft/mc-mods/no-chat-reports).

#### Official posts

* [Report a Player in Minecraft: Java Edition](https://help.minecraft.net/hc/en-us/articles/7149823936781-Player-Reporting-in-Minecraft-Java-Edition)
* [Guidelines for Reporting Inappropriate Player Behavior in Minecraft](https://help.minecraft.net/hc/en-us/articles/7317376541197)
* [Banned Minecraft Accounts and the Appeal Process](https://help.minecraft.net/hc/en-us/articles/4408964729869-Why-Have-I-Been-Banned-from-Minecraft-)
* [Our Commitment to Player Safety](https://help.minecraft.net/hc/en-us/articles/8047895358605-Our-Commitment-to-Player-Safety)
* [Community Standards](https://www.minecraft.net/en-us/community-standards)

### I have more questions.

Feel free to ask [in our Discord](https://discord.gg/fuWK8ns).