This page describes the actions server owners can take to protect their users from chat reports.

### All 1.18- backend servers

No changes necessary, chat reporting doesn't exist (even if using protocol translators like ViaVersion).

Users who have No Chat Reports on the client will get a ![yellow ℹ️](https://i.ibb.co/YXQdJRr/yellow.png) icon near chat input box.

### All 1.19+ backend servers

Set `enforce-secure-profile` to `false` in _server.properties_.

  - This doesn't disable chat reporting by itself, but allows users to join without signing their messages, for example when this same mod is installed in client.
  - If no other measures are taken alongside this, _vanilla clients_ will see a warning toast in the top right corner and they will still sign the messages.
    - That means anyone can report them, but they cannot report users who use No Chat Reports. To avoid those problems, use one of the plugins/mods below.

If no other plugins are applied, users who have No Chat Reports on the client will get a ![yellow ℹ️](https://i.ibb.co/YXQdJRr/yellow.png) icon near chat input box.

### Velocity

Set `force-key-authentication` to `false` in _velocity.toml_.

  - This doesn't disable chat reporting by itself, but allows users to join without signing their messages, for example when this same mod is installed in client.
  - If no other measures are taken alongside this, _vanilla clients_ will see a warning toast in the top right corner and they will still sign the messages.
    - That means anyone can report them, but they cannot report users who use No Chat Reports. To avoid those problems, use one of the plugins/mods below.

If no other plugins are applied, users who have No Chat Reports on the client will get a ![yellow ℹ️](https://i.ibb.co/YXQdJRr/yellow.png) icon near chat input box.

### BungeeCord/Waterfall

Set `enforce_secure_profile` to `false` in _config.yml_.

  - This doesn't disable chat reporting by itself, but allows users to join without signing their messages, for example when this same mod is installed in client.
  - If no other measures are taken alongside this, _vanilla clients_ will see a warning toast in the top right corner and they will still sign the messages.
    - That means anyone can report them, but they cannot report users who use No Chat Reports. To avoid those problems, use one of the plugins/mods below.

If no other plugins are applied, users who have No Chat Reports on the client will get a ![yellow ℹ️](https://i.ibb.co/YXQdJRr/yellow.png) icon near chat input box.

### Paper/Purpur/Pufferfish/Spigot

Install [FreedomChat](https://modrinth.com/mod/freedomchat) and ensure `rewrite-chat`, `claim-secure-chat-enforced` and `send-prevents-chat-reports-to-client` are all set to `true` inside the FreedomChat's config folder.

If the config is set set; users will get a ![green ✅](https://i.ibb.co/LPXNKRM/green.png) icon near chat input box,

*(Spigot itself will however not be able to support the `send-prevents-chat-reports-to-client` feature itself as a whole)*

#### Leaves (paper downstream)

Set `settings.misc.no-chat-sign` to `true` in _leaves.yml_

Users who have No Chat Reports on the client will get a ![green ✅](https://i.ibb.co/LPXNKRM/green.png) icon near chat input box.

### Fabric/Quilt/Forge

Install the same [No Chat Reports](https://www.curseforge.com/minecraft/mc-mods/no-chat-reports) mod.

By default it expects the clients to have the same mod installed to join your server. 

If you want to allow vanilla clients to join, set `demandOnClient` to `false`. If you do that, it is also recommended to set `convertToGameMessage` to `true` to avoid ![red markings](https://i.ibb.co/ftRMqHL/exclamation.png) icons on the right of the messages.

Users who have No Chat Reports on the client will get a ![green ✅](https://i.ibb.co/LPXNKRM/green.png) icon near chat input box.

### Minecraft Realms

[Mojang monitors all chats in Realms](https://help.minecraft.net/hc/en-us/articles/8047895358605-Our-Commitment-to-Player-Safety#h_01G95X76WR1PM97XBXDE7G25KE) and if you are found to violate [Minecraft's Community Standards](https://www.minecraft.net/en-us/community-standards) - even with consensus between chat participants - you _will_ be banned, temporarily or permanently, from all multiplayer services.

- The most seamless option to circumvent that is to [encrypt your chat with No Chat Reports](To-Encrypt-or-Not-To-Encrypt#realms).
- [There is also a workaround datapack](https://www.planetminecraft.com/data-pack/no-more-chat-reports-datapack/) where you can use a book to chat, but all messages typed to chatbox directly are monitored and reportable.
- [Consider getting a real host](https://bisecthosting.com/AIZISTRAL) to avoid surveillance altogether (use promocode AIZISTRAL for 25% off first month).

Users who have No Chat Reports on the client will get a ![red ⚠️ with two exclamation marks](https://i.ibb.co/WcVggrL/chat-status-icons-extended.png) icon near chat input box.