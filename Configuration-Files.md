No Chat Reports has three configuration files - `NCR-Client.json`, `NCR-ServerPreferences.json` and `NCR-Common.json`, all of which are located in `NoChatReports` folder inside `config` folder in `.minecraft` directory or server installation directory. 

* `NCR-Client.json` contains options that are effective on client side, and thus it will not be generated on dedicated servers;
* `NCR-ServerPreferences.json` stores signing mode preferences for individual servers, which can be configured in-game by clicking on safety status button in chat screen. Like `NCR-Client.json`, it is not generated on dedicated servers;
* `NCR-Common.json` contains options that affect server or both sides. Server options are present on client too since they are relevant when hosting LAN servers.

Configuration files are only read when the game or server starts, so changes made to them by hand take effect after a restart.

Mod versions that still supported chat encryption also had `NCR-Encryption.json` file; see [To Encrypt or Not to Encrypt](To-Encrypt-or-Not-to-Encrypt).

# Available Options

### <u>**Option:**</u> `demandOnClient`<br>
**Side:** Server<br>
**Description:** Makes the server require all joining clients to have No Chat Reports installed.

### <u>**Option:**</u> `demandOnClientMessage`<br>
**Side:** Server<br>
**Description:** Disconnect message that the server sends when `demandOnClient` is enabled and someone tries to join without No Chat Reports installed.

### <u>**Option:**</u> `demandOnServer`<br>
**Side:** Client<br>
**Description:** Prevents the client from joining servers that don't have No Chat Reports installed.

### <u>**Option:**</u> `enableDebugLog`<br>
**Side:** Both<br>
**Description:** Enables logging of certain debug information. This is generally useless for non-developers.

### <u>**Option:**</u> `convertToGameMessage`<br>
**Side:** Server<br>
**Description:** Makes the server convert all player messages into system messages. System messages don't have any signatures attached and cannot be reported; on unmodified clients they will display with gray bar to the left.

### <u>**Option:**</u> `showServerSafety`<br>
**Side:** Client<br>
**Description:** Allows the client to display server safety status in bottom-right corner of chat screen. The icon is hoverable for additional information:

![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-tooltip.png)

Currently, there are 6 safety levels:
1. ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) **Unknown.** The state of chat reporting is not yet known, you must send one message for No Chat Reports to detect it.
2. ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) **Secure.** The server has No Chat Reports installed, or prevents chat reporting on entire server in some other way.
3. ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) **Unintrusive.** Server itself does not prevent chat reports, but has `enforce-secure-profile` disabled and allows players to send unsigned messages. Players on vanilla clients are still at risk, but No Chat Reports can protect you and them if installed on client.
4. ![red ⚠️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-insecure.png) **Insecure.** Server does not prevent chat reports and has `enforce-secure-profile` enabled, not allowing anyone to send unsigned messages. Every message you send can be reported.
5. ![red eye](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-realms.png) **Realms.** Realms enforces chat signing and monitors all chat, taking actions against players even if nobody reports others.
6. ![exclamation on black-purple](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-undefined.png) **Undefined.** Likely indicates that mod has encountered a bug, [please report it](https://github.com/Aizistral-Studios/No-Chat-Reports/issues) and include your logs.

### <u>**Option:**</u> `defaultSigningMode`<br>
**Side:** Client<br>
**Description:** Determines signing mode that is effective for servers without individual signing mode preference set. Currently there are 4 selectable modes:

- **Always** (`ALWAYS`)<br>This mode automatically enables message signing as soon as you enter the server, identically to how vanilla client would.
- **Never** (`NEVER`)<br>In this mode messages are never signed, and all server requests to sign them are ignored.
- **Prompt** (`PROMPT`)<br>In this mode messages are not signed by default, but if server demands signing - you will be shown a pop-up screen where you can enable signing for one session.
- **On Demand** (`ON_DEMAND`)<br>Similar to prompt mode, but instead of showing pop-up screen signing will just be enabled automatically as soon as server demands it.

### <u>**Option:**</u> `hideInsecureMessageIndicators`<br>
**Side:** Client<br>
**Description:** Prevents the client from displaying "Not Secure" indicators, in the form of gray bar to the left of chat message:

![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/indicator-insecure.png)

Before Minecraft 1.19.3, the bar was red and accompanied by `(!)` icon to the right of chat message.

### <u>**Option:**</u> `hideModifiedMessageIndicators`<br>
**Side:** Client<br>
**Description:** Prevents the client from displaying "Modified" indicators, in the form of gray bar to the left and `(?)` icon to the right of chat message:

![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/indicator-modified.png)

Before Minecraft 1.19.3, the bar and the `(?)` icon were yellow.

### <u>**Option:**</u> `hideSystemMessageIndicators`<br>
**Side:** Client<br>
**Description:** Prevents the client from displaying special indicators for system messages, in the form of gray bar to the left:

![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/indicator-system.png)

### <u>**Option:**</u> `hideWarningToast`<br>
**Side:** Client<br>
**Description:** Removes a warning toast that is displayed when entering servers with disabled `enforce-secure-profile`:

![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/warning-toast.png)

### <u>**Option:**</u> `alwaysHideReportButton`<br>
**Side:** Client<br>
**Description:** Prevents the client from ever showing report button in Social Interactions screen. This is disabled by default, and mod simply makes button inactive on servers that have No Chat Reports installed, adding an explanation to the tooltip of the button.

### <u>**Option:**</u> `disableTelemetry`<br>
**Side:** Client<br>
**Description:** Allows the mod to disable built-in telemetry, similar to how [No Telemetry](https://www.curseforge.com/minecraft/mc-mods/no-telemetry) does.

### <u>**Option:**</u> `removeTelemetryButton`<br>
**Side:** Client<br>
**Description:** If enabled and `disableTelemetry` is set to true - removes telemetry button from vanilla options menu.

### <u>**Option:**</u> `skipRealmsWarning`<br>
**Side:** Client<br>
**Description:** Prevents the client from displaying warning screen when opening Realms menu. This is enabled automatically when you check "Don't show again" box in that screen:

![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/realms-warning.png)

### <u>**Option:**</u> `verifiedIconEnabled`<br>
**Side:** Client<br>
**Description:** Allows the mod to display special icon in multiplayer menu for servers that have No Chat Reports or some other anti-chat-reporting measures installed:
![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/verified-icon.png)

### <u>**Option:**</u> `verifiedIconOffsetX`<br>
**Side:** Client<br>
**Description:** Defines X-axis offset for rendering of "Safe Server" icon.

### <u>**Option:**</u> `verifiedIconOffsetY`<br>
**Side:** Client<br>
**Description:** Defines Y-axis offset for rendering of "Safe Server" icon.

### <u>**Option:**</u> `addQueryData`<br>
**Side:** Server<br>
**Description:** Allows the server to send additional data to client when handling pings. This is used for displaying "Safe Server" icon, as well as some other technical purposes.

### <u>**Option:**</u> `showNCRButton`<br>
**Side:** Client<br>
**Description:** Adds a button that completely enables or disables the mod to multiplayer menu; see `enableMod`. The button is always shown while the mod is disabled:
![image](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/ncr-button.png)

### <u>**Option:**</u> `enableMod`<br>
**Side:** Both<br>
**Description:** Completely enables or disables the mod, on client and dedicated server alike. Changing this option only takes effect after the game or server is restarted. While the mod is disabled, all of its functionality is suppressed, with the exception of toggle button in multiplayer menu; see `showNCRButton`.

In builds released before November 2026 (those without `MC` prefix in their version) this option was located in `NCR-Client.json`, only affected most of the mod's client-sided functionality and took effect immediately. Its value from `NCR-Client.json` is not carried over.

### <u>**Option:**</u> `hideSigningRequestMessage`<br>
**Side:** Client<br>
**Description:** Hides message that shows up when server rejects unsigned chat message, in cases where No Chat Reports successfully intercepts it to show "Chat Signing Requested" screen.

# Removed Options

### <u>**Option:**</u> `showReloadButton`<br>
**Side:** Client<br>
**Description:** Added a button for config reloading to Multiplayer menu. Removed in November 2026 builds, since configuration files are now only read at startup.

### <u>**Option:**</u> `whitelistedServers`<br>
**Side:** Client<br>
**Description:** Contained servers for which "Unsafe Server" warning screen should never display. Removed in 1.19.3-v1.18.0, where it was replaced by signing mode preferences.

### <u>**Option:**</u> `whitelistAllServers`<br>
**Side:** Client<br>
**Description:** Made the mod behave as if all servers were added to `whitelistedServers` list. Removed in 1.19.3-v1.18.0 along with that list.

### <u>**Option:**</u> `versionEasterEgg`<br>
**Side:** Client<br>
**Description:** In 1.19.1 builds of the mod, was responsible for replacement of "1.19.1" with "1.19.84" in title screen and window title.

### <u>**Option:**</u> `suppressVanillaSecurityNotices`<br>
**Side:** Client<br>
**Description:** Formerly combined `hideRedChatIndicators`, `hideYellowChatIndicators`, `hideGrayChatIndicators` and `hideWarningToast` as a single option.

### <u>**Option:**</u> `reconnectAwaitSeconds`<br>
**Side:** Client<br>
**Description:** Number of seconds which client should wait before automatic reconnect once server rejects connection without chat signing key, assuming user agreed to enter unsafe server.

### <u>**Option:**</u> `postDisconnectAwaitSeconds`<br>
**Side:** Client<br>
**Description:** Similar to `reconnectAwaitSeconds`, but countdown starts as soon as player disconnects from the server normally. If this delay is greater than `reconnectAwaitSeconds` when they try to re-join the server - then it will apply instead.

### <u>**Option:**</u> `signingCheckDelaySeconds`<br>
**Side:** Client<br>
**Description:** Delay for checking whether whitelisted servers still enforce chat signing, in seconds. Setting this to 0 will cause check to be performed on every login attempt, similar to non-whitelisted servers.

### <u>**Option:**</u> `serverSigningChecks`<br>
**Side:** Client<br>
**Description:** Map of whitelisted servers to last signing enforcement check times, in epoch seconds. This typically does not have to be edited manually.