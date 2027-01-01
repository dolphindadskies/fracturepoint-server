# Join Fracturepoint SMP

**Minecraft Java Edition 26.2** · `play.fracturepointsmp.com` · [World and first night](https://fracturepointsmp.com/#first-night) · [Server rules](../SERVER-RULES.md)

## Join with vanilla Minecraft

1. Open **Java Edition 26.2 → Multiplayer → Add Server**.
2. Enter `play.fracturepointsmp.com`. Choose **Done → Join Server**.
3. Accept the server artwork if prompted. Type `/guide` for help.

You can play without installing any mods. If the website won’t open, join from Minecraft with the address above. The remaining steps are optional.

**In-game starter kit** · The barrel dupe event runs through January 15, 2027 (Pacific time). Everyone can use [`/starterkit`](https://fracturepointsmp.com/#starterkit) as often as they like during dupe events. Type `/duping` to check. No client download is needed for this command.

## Add proximity voice

Already hearing other players? Keep your current profile.

### Windows with the official Minecraft Launcher

1. Quit Minecraft and its launcher. Open the [Fracturepoint player pack page](https://fracturepointsmp.com/join?manual=1) and choose **Download for Windows**.
2. Open **Fracturepoint Setup**. It’s an unsigned community installer, so Windows may show a publisher warning. Only proceed if you trust the file. Setup needs no password. Use the official launcher for sign-in.
3. Keep the launcher in front while setup tries to start the game. If Play stays on screen, choose **Java Edition → Installations → Fracturepoint SMP → Play**. Use the saved **Fracturepoint SMP** entry in Multiplayer if the game doesn’t join automatically.
4. Press **V** in the game. Select your microphone and headphones. Choose a push-to-talk key or voice activation, then try the microphone test.

### Prism Launcher or Modrinth on Windows, macOS or Linux

1. [Download the Java 26.2 player pack](https://fracturepointsmp.com/Fracturepoint-26.2-1.2.1.mrpack) and import it into [Prism Launcher](https://prismlauncher.org/download/) or the [Modrinth App](https://modrinth.com/app).
2. Launch the imported profile and open **Multiplayer → Fracturepoint SMP → Join**. Allow the managed update if prompted. If Minecraft asks for a restart, close it and launch that same profile again.
3. Press **V** to select your microphone, headphones and talk mode.

**Next time**, start the same Fracturepoint profile. AutoModpack checks for updates. There’s no need to run setup again each session.

[Discord help](https://discord.gg/Wy9r5aJ4EH)

## Know when voice is ready

- **Press V** to open the voice menu. **Settings** contains the microphone test and audio-device choices. Custom clients may use a different key. Check **Options → Controls → Key Binds → Voice Chat**.
- **Push to talk** — hold the key you chose while speaking. It has no assigned key until you choose one. **Voice activation** — check the microphone is unmuted. **M** toggles microphone mute with the default key bindings.
- A talking icon indicates speech activity. **No icon while everyone is quiet does not, by itself, mean voice is disconnected.** A muted microphone, disabled speaker and disconnected plug are different states.
- Voice icons are enabled by default. If you hid them, open **V** and check the eye/icon visibility control and the HUD icon settings.
- Normal proximity voice reaches **55 blocks horizontally** in the same dimension, even when one person is far above or below the other. Voice whispers use a shorter range. Private text chat is separate. Use `/msg PlayerName hello` to whisper in text.

## If you cannot hear or be heard

1. Make sure you launched the **Fracturepoint pack profile**. Joining through normal Java Minecraft does not install voice mods by itself.
2. Open **V → Settings**. Select the microphone and output device you actually use, check the microphone test, and check the voice volume and talk mode. A local microphone test checks your input. It does not by itself prove another player can hear you.
3. Check that voice is not disabled, your microphone is not muted in voice-activation mode, and both players are close enough. In push-to-talk mode, hold your assigned key.
4. If you see **Voice chat not connected** or a disconnected-plug icon, disconnect from Minecraft and join again. After a pack update, fully close and relaunch this profile first. Do not reinstall everything as your first step.
5. If the disconnected state remains, ask in Discord for help. Mention the launcher/profile you used, the exact message and whether the microphone test works. A network, VPN or firewall can block voice even while Minecraft itself connects. Voice uses UDP 24454. Do not disable your firewall as a general fix.

Each player chooses their own microphone and talk mode once. The pack does not turn on an always-open microphone or bypass operating-system permissions. See [Simple Voice Chat's setup guide](https://dev.modrepo.de/minecraft/voicechat/wiki/client_setup) and [troubleshooting guide](https://dev.modrepo.de/minecraft/voicechat/wiki/troubleshooting).

## Alternative download

If the main site is unreachable, GitHub also hosts the [earlier full fallback pack](https://github.com/dolphindadskies/fracturepoint-server/raw/refs/heads/main/downloads/Fracturepoint-full-fallback-26.2-1.0.1.mrpack) and [lightweight AutoModpack starter](https://github.com/dolphindadskies/fracturepoint-server/raw/refs/heads/main/downloads/Fracturepoint-starter-26.2-1.0.1.mrpack). These are older builds. Expect a managed update and possible restart. Import only one pack per profile. See [checksums for these GitHub files](SHA256SUMS.txt).

## Your saved server entry

The current pack includes the Fracturepoint SMP entry. On a vanilla profile, use **Add Server** to save it.

## What's included

The current managed pack includes AutoModpack, Simple Voice Chat, Fabric API, Sodium, Lithium and [Bobby](https://modrinth.com/mod/bobby). The server also offers the Fracturepoint menu. Each player chooses their own audio devices.

## Cannon videos and build resources

See the [pearl launcher and orbital cannon guide](../guides/CANNONS.md) for creator videos, schematics and the differences between the original machines and our setup.

## Credits

- [AutoModpack](https://modrinth.com/mod/automodpack) by Skidam and contributors.
- [Simple Voice Chat](https://modrinth.com/mod/simple-voice-chat) by Max Henkel and contributors. [Modpack permission](https://dev.modrepo.de/minecraft/voicechat/faq).
- [Fabric API](https://modrinth.com/mod/fabric-api) by FabricMC.
- [Sodium](https://modrinth.com/mod/sodium) and [Lithium](https://modrinth.com/mod/lithium) by CaffeineMC and contributors.
