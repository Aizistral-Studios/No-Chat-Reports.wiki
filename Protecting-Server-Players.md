This page describes the actions server owners can take to protect their users from chat reports. **Make sure you follow _all_ steps that match your server's configuration, not just one of them.**

### All 1.18- backend servers

No changes necessary, chat reporting doesn't exist (even if using protocol translators like ViaVersion).

Users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.

### All 1.19+ backend servers

Set `enforce-secure-profile` to `false` in _server.properties_.

  - This doesn't disable chat reporting by itself, but allows users to join without signing their messages, for example when this same mod is installed in client.
  - If no other measures are taken alongside this, _vanilla clients_ will see a warning toast in the top right corner and they will still sign the messages.
    - That means anyone can report them, but they cannot report users who use No Chat Reports. To avoid those problems, use one of the plugins/mods below.

Users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.

### Vanilla server (not recommended)

You can disable forced signing with the instructions on "All 1.19+ backend servers" and use No Chat Reports on the client to prevent reportability.

No known method exists to protect normal chat server-side. [Consider using alternative chat methods](To-Encrypt-or-Not-to-Encrypt#alternatives).

Users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.

### Velocity

Set `force-key-authentication` to `false` in _velocity.toml_.

  - This doesn't disable chat reporting by itself, but allows users to join without signing their messages, for example when this same mod is installed in client.
  - If no other measures are taken alongside this, _vanilla clients_ will see a warning toast in the top right corner and they will still sign the messages.
    - That means anyone can report them, but they cannot report users who use No Chat Reports. To avoid those problems, use one of the plugins/mods below.

If no other plugins are applied, users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.

To prevent chat reports on the proxy itself, regardless of what the backend servers run, additionally install the Velocity jar of [NoChatReports-Server](https://github.com/PenguinTijn/NoChatReports-Server) (a community plugin, requires Velocity 4.0+ and Java 25+). With it, users who have No Chat Reports on the client will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

### BungeeCord/Waterfall

Set `enforce_secure_profile` to `false` in _config.yml_.

  - This doesn't disable chat reporting by itself, but allows users to join without signing their messages, for example when this same mod is installed in client.
  - If no other measures are taken alongside this, _vanilla clients_ will see a warning toast in the top right corner and they will still sign the messages.
    - That means anyone can report them, but they cannot report users who use No Chat Reports. To avoid those problems, use one of the plugins/mods below.

If no other plugins are applied, users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.

To prevent chat reports on the proxy itself, regardless of what the backend servers run, additionally install the BungeeCord jar of [NoChatReports-Server](https://github.com/PenguinTijn/NoChatReports-Server) (a community plugin, requires Java 21+). With it, users who have No Chat Reports on the client will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

### Paper/Purpur/Pufferfish/Folia

Install [FreedomChat](https://modrinth.com/mod/freedomchat) and ensure `rewrite-chat` and `send-prevents-chat-reports-to-client` are set to `true` inside the FreedomChat's config folder.

If the config is set, users will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

Alternatively, install the Bukkit jar of [NoChatReports-Server](https://github.com/PenguinTijn/NoChatReports-Server) (a community plugin, requires Java 25+). It works with its default config and gives users the same ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon.

#### Leaves (paper downstream)

Set `settings.misc.no-chat-sign` to `true` in _leaves.yml_

Users who have No Chat Reports on the client will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

### Spigot (not recommended)

Install [Liberated Chat](https://modrinth.com/plugin/liberated-chat).

Users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.

Alternatively, install the Bukkit jar of [NoChatReports-Server](https://github.com/PenguinTijn/NoChatReports-Server) (a community plugin, requires Java 25+). With it, users who have No Chat Reports on the client will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

### Fabric/Forge/NeoForge

Install the same [No Chat Reports](https://www.curseforge.com/minecraft/mc-mods/no-chat-reports) mod.

**Note:** Since 1.20.2, vanilla users will get the "messages not signed" warning (as removing it server-side may go against [Minecraft Usage Guidelines](https://www.minecraft.net/en-us/usage-guidelines#main-content:~:text=You%20don%E2%80%99t%20hide%20or%20alter)). Users can still hide it for themselves by using NCR on the client.

Users who have No Chat Reports on the client will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

### Quilt (not recommended)

No Chat Reports is incompatible since Minecraft 1.20 due to [#423](https://github.com/Aizistral-Studios/No-Chat-Reports/issues/423) and no known alternatives exist.

You can still disable forced signing for clients using "All 1.19+ backend servers" instructions above, but for preventing reporting entirely, consider using another mod loader, such as Fabric.

Users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.

### Offline mode servers (not recommended)

Offline mode (`online-mode=false`) prevents vanilla clients from signing (and therefore reporting) messages. However, it also allows anyone to impersonate others by logging in with any username, so it is not recommended. You can install plugins like AuthMe to prevent players from impersonating others.

Users who have No Chat Reports on the client will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

### Minecraft Realms (not recommended)

[Mojang monitors all chats in Realms](https://help.minecraft.net/hc/en-us/articles/8047895358605-Our-Commitment-to-Player-Safety#h_01G95X76WR1PM97XBXDE7G25KE) and if you are found to violate [Minecraft's Community Standards](https://www.minecraft.net/en-us/community-standards) - even with consensus between chat participants - you _will_ be banned, temporarily or permanently, from all multiplayer services.

- [Consider using alternative chat methods](To-Encrypt-or-Not-to-Encrypt#alternatives).
- [Consider getting a real host](https://bisecthosting.com/AIZISTRAL) to avoid surveillance altogether (use promocode AIZISTRAL for 25% off first month).

Users who have No Chat Reports on the client will get a ![red eye](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-realms.png) icon near chat input box.

### LAN worlds

Simply host from a client that has [No Chat Reports](https://www.curseforge.com/minecraft/mc-mods/no-chat-reports).

Users who have No Chat Reports on the client will get a ![green ✅](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-secure.png) icon near chat input box.

### LAN-like worlds

_Such as [e4mc](https://e4mc.link/), [World Host](https://modrinth.com/mod/world-host), [Essential](https://essential.gg/) etc_

Simply host from a client that has [No Chat Reports](https://www.curseforge.com/minecraft/mc-mods/no-chat-reports).

Users who have No Chat Reports on the client will get ![question mark on blue](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unknown.png) icon on join and, after sending the first chat message, ![yellow ℹ️](https://raw.githubusercontent.com/wiki/Aizistral-Studios/No-Chat-Reports/images/safety-unintrusive.png) icon near chat input box.