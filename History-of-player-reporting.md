* **2021 or earlier** Minecraft adds a [player reporting form](https://help.minecraft.net/hc/en-us/requests/new?ticket_form_id=4416074743565) to its website.
* **1.19**
  * [22w17a](https://minecraft.wiki/w/Java_Edition_22w17a#Gameplay) introduced the concept of signed messages, which is a verification method that ensures each message was sent by that user and not the server. It also added a toggle for servers to prevent entering players who did not sign theirs, though the option was disabled by default.
  * [22w18a](https://minecraft.wiki/w/Java_Edition_22w18a#General) started signing the messages sent by `/say`, `/msg`, `/teammsg`, and `/me`.
  * [22w19a](https://minecraft.wiki/w/Java_Edition_22w19a#General) added an option for players to hide messages by other players who did not sign their messages.
  * Some snapshot also introduced a way to modify chat messages by filtering words, [presumably for Realms](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Related-questions-FAQ#does-java-edition-have-a-profanity-filter).
* **1.19.1**
  * [22w24a](https://minecraft.wiki/w/Java_Edition_22w24a#General) introduced the chat reporting interface.
  * [1.19.1-pre.1](https://minecraft.wiki/w/Java_Edition_1.19.1_Pre-release_1#General) introduced account-wide bans.
  * [1.19.1-rc.1](https://minecraft.wiki/w/Java_Edition_1.19.1_Release_Candidate_1) removed the "Extreme violence or gore", "Nudity or pornography", and "Profanity" categories. It was also Mojang's initial "final" plan of how the reporting system would work. Due to major exploits found by the community though, the release of 1.19.1 was postponed by a month.
  * [1.19.1-pre.2](https://minecraft.wiki/w/Java_Edition_1.19.1_Pre-release_2#General) introduced red bars and `(!)` indicators on unsigned messages, yellow bars and `(?)` indicators on "modified" messages. It also made the system enabled on new servers by default.
  * [1.19.1-pre.3](https://minecraft.wiki/w/Java_Edition_1.19.1_Pre-release_3#General_2) introduced gray indicators for system messages.
  * [1.19.1-pre.4](https://minecraft.wiki/w/Java_Edition_1.19.1_Pre-release_4#General) fixed an exploit where players could add new messages to a report that weren't there previously. It also introduced the concept of deleted messages, where the server can remove any message from the client.
  * [1.19.1-rc.2](https://minecraft.wiki/w/Java_Edition_1.19.1_Release_Candidate_2#General) introduced a warning toast to players entering a server where the server does not restrict the joining of non-signing users. Practically, this toast mostly affected vanilla and vanilla-like servers, as other servers quickly found a way to remove it.
* [**1.19.2**](https://minecraft.wiki/w/Java_Edition_1.19.2#Fixes) fixed an exploit where some players could kick everyone else by abusing chat signing features.
* **1.19.3**
  * [22w42a](https://minecraft.wiki/w/Java_Edition_22w42a#Gameplay) did the following:
    * removed red `(!)` indicators on unsigned messages and made the bar gray
    * on modified messages the `(?)` indicator is now gray and the icon is no longer displayed if only the style was changed
    * deleted messages are now displayed for 3 seconds and are replaced by a system message
    * players are now able to join all servers and use most commands (except any message-related commands) even if they don't sign their chat.
  * [22w43a](https://minecraft.wiki/w/Java_Edition_22w43a#General) introduced chat report drafts.
* **1.19.4**
  * [23w03a](https://minecraft.wiki/w/Java_Edition_23w03a#General_2) made clients attempt to start signing their messages on server join, if it didn't happen on client start.
  * [1.19.4-pre.4](https://minecraft.wiki/w/Java_Edition_1.19.4_Pre-release_4#Fixes) fixed a bug where the user could get kicked due to signing requirement after changing their chat settings.
* **2023-08-02** [Minecraft changed its EULA](https://www.minecraft.net/en-us/article/minecraft-eula-and-commercial-usage-guidelines-updates) and created a new page called [Minecraft Usage Guidelines](https://www.minecraft.net/en-us/usage-guidelines). Among other things it states:
  * > Regardless of how you choose to make money to support your server, you may only do so if: \[...] You don’t hide or alter any of the dialogs or prompts that are part of Minecraft (this includes the End User License Agreement (EULA), warning messages, and error messages)"
    * To comply with that, No Chat Reports [no longer allows hiding "messages cannot be verified" toast serverside](https://github.com/Aizistral-Studios/No-Chat-Reports/blob/118eff66e6da2ea5507f568d7ade8741434005b3/docs/CHANGELOG.md#build-1202-v230).
    * As of 2023-09-28, other servers and plugins are likely not aware of the change, as even Hypixel still hides the toast.
* **1.20.2**
  * [23w32a](https://minecraft.wiki/w/Java_Edition_23w32a) made clients no longer disconnect when receiving invalid chat messages, instead a placeholder message will be shown in chat.
  * [23w33a](https://minecraft.wiki/w/Java_Edition_23w33a) added [skin and username reporting](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Skin-and-username-reporting-FAQ), removed "impersonation" as a report category and added "generic" report category.
* **2023-11-07** - [Mojang announced the Official Minecraft Server List](https://www.minecraft.net/en-us/article/the-official-minecraft-server-list-live), which features [the "Beacon of Safety badge"](https://findmcserver.com/parents#features) that requires the server to have chat reporting, profanity filter and a manual review by the site's admins. No Java Edition servers have the badge yet.
* [**1.21.5-pre2**](https://minecraft.wiki/w/Java_Edition_1.21.5_Pre-Release_1#General) - implemented some changes for clientside exploit prevention (against servers sending messages with incorrect timestamps)
* **2025-07-28** - Xbox [announced age verification in the UK](https://news.xbox.com/en-us/2025/07/28/xbox-age-verification-uk/) and "more regions in the future". On UK this will take effect from February 2026. Exact behavior on Java Edition remains to be seen.
* **2026-02-15** - Aforementioned age verification starts to take effect for UK users. Affected users will not be able to use 3rd party launchers, chat or commands.
* [**26.1 Snapshot 7**](https://minecraft.wiki/w/Java_Edition_26.1_Snapshot_7#General) - Users affected by age verification who decide to not verify can open chat, use commands and see system messages again. On servers without chat reporting, they can also see player messages and sometimes even use `/msg`.
* [**26.4 Snapshot 3**](https://minecraft.wiki/w/Java_Edition_26.4_Snapshot_3#General_2) - Chat can now be limited to friends only (in practice likely all players still) if set so on Xbox. Friend list and Social Interactions (now "Other players") have been redesigned. It is possible to report your friends' skin or username at any time.

_See also: Minecraft Wiki's history sections for_ [_Social Interactions_](https://minecraft.wiki/w/Social_interactions#History) _and_ [_Chat_](https://minecraft.wiki/w/Chat#History)_._