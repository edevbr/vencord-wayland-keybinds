<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="WaylandKeybinds: Discord global mute, deafen and push-to-talk that keep working when GNOME drops the key release">
</p>

<p align="center">
  <b>Set a key in Discord's own Keybinds screen and it works in every app on GNOME Wayland,<br>like Discord on Windows.</b>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-3A3E47?style=flat-square&labelColor=1C1E24" alt="License: GPL-3.0"></a>
  <img src="https://img.shields.io/badge/platform-Linux-3A3E47?style=flat-square&labelColor=1C1E24" alt="Platform: Linux">
  <img src="https://img.shields.io/badge/desktop-GNOME%20Wayland-3A3E47?style=flat-square&labelColor=1C1E24" alt="Desktop: GNOME Wayland">
  <a href="https://vencord.dev"><img src="https://img.shields.io/badge/Vencord-plugin-3A3E47?style=flat-square&labelColor=1C1E24" alt="Vencord plugin"></a>
  <a href="#compatibility"><img src="https://img.shields.io/badge/tested%20with-Discord%201.0.168-7BD88F?style=flat-square&labelColor=1C1E24" alt="Tested with Discord 1.0.168"></a>
</p>

<p align="center">
  <a href="#why-it-exists">Why it exists</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#how-it-works">How it works</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#install">Install</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#use">Use</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#compatibility">Compatibility</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#limits">Limits</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#faq">FAQ</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#development">Development</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#author">Author</a>
</p>

<p align="center">
  <sub>Home of the project: <a href="https://git.evandro.dev.br/evandro/vencord-wayland-keybinds">git.evandro.dev.br/evandro/vencord-wayland-keybinds</a>, on my self-hosted Gitea. GitHub only carries this copy for reach.</sub>
</p>

## Why it exists

**WaylandKeybinds** is a [Vencord](https://vencord.dev) plugin for the Discord desktop app on Linux.

Discord already hands your keybinds to GNOME through the `GlobalShortcuts` portal, but GNOME loses the key release whenever a modifier is let go first, and Discord's mute and deafen only act on the release. The plugin fixes this inside Discord's own **Keybinds** screen: whatever key you choose there becomes global, like Discord on Windows.

<p align="center">
  <img src="./assets/readme/proof.svg" width="100%" alt="Timeline of one Ctrl+Shift+F10 hold with Ctrl+Shift let go first, in three lanes. GNOME sends a press and key repeats but no release. Discord alone never toggles and ignores the next press. With WaylandKeybinds the mute toggles on the press, and silence after a re-registration means the key was released">
</p>

**Measured** on GNOME 50 with Discord 1.0.168: every press toggled the mute exactly once, 11 to 16 ms after GNOME's signal, including a 6-second hold that GNOME repeated 57 times.

### Why Discord's keybinds break on GNOME

- **The release gets lost.** GNOME's compositor looks up a shortcut's release using the modifiers still held at that moment. Let <kbd>Ctrl</kbd> or <kbd>Shift</kbd> go before the main key and the release never matches, so the portal never sends `Deactivated` ([`process_event`](https://gitlab.gnome.org/GNOME/mutter/-/blob/main/src/core/keybindings.c)).
- **Toggles wait for that release.** Mute, deafen and most other toggles fire on the key **release** only.
- **One lost release costs two gestures.** Discord's native module ignores further presses until it sees a release, so after one lost release the next gesture disappears too.
- **The Keybinds screen warns for no reason.** GNOME describes the trigger as `Press <Shift><Control>F10` while Discord expects `CTRL+SHIFT+F10`, so every working shortcut is flagged as different from the system one.

## How it works

<p align="center">
  <img src="./assets/readme/flow.svg" width="100%" alt="How the fix works, step by step. The action fires on the press. One second later the plugin re-registers the shortcut, which clears Discord's stuck state. It then listens for 300 ms. A key repeat from GNOME means the keys are still held; silence means they were released and push-to-talk stops">
</p>

- **Toggles fire on the press.** Mute, deafen, streamer mode and the rest no longer depend on the release.
- **A lost release is found out.** One second after a press the plugin re-registers the shortcut, which clears Discord's stuck state, then listens for 300 ms. While the keys are held, GNOME's key repeat answers within a few milliseconds and the plugin checks again; silence means they were released. That is how push-to-talk stops even when the release is lost. A real release still stops it at once.
- **GNOME's trigger format is read correctly.** The Keybinds screen stops warning about a mismatch.
- **Nothing else changes.** The plugin does nothing unless Discord registers the keybind through the Wayland portal. It runs in the renderer only: no native code, no new dependency, no DOM clicks.

## Install

You need a [Vencord source checkout](https://docs.vencord.dev/installing/), because user plugins are compiled into your build.

```sh
cd /path/to/Vencord
git clone https://git.evandro.dev.br/evandro/vencord-wayland-keybinds.git \
  src/userplugins/waylandKeybinds.discordDesktop
pnpm build
pnpm inject
```

Prefer GitHub? The mirror has the same code, only the clone line changes:

```sh
git clone https://github.com/edevbr/vencord-wayland-keybinds.git \
  src/userplugins/waylandKeybinds.discordDesktop
```

Restart Discord. The plugin is on by default; you can find it as **WaylandKeybinds** in Vencord's plugin list. Its info panel shows whether the fix is active, how many keybinds GNOME has registered, and a button that opens Discord's Keybinds page.

> [!IMPORTANT]
> Keep the folder name `waylandKeybinds.discordDesktop`. The suffix limits the plugin to the Discord desktop app, the only place where Discord's native keybind module exists.

## Use

1. Open Discord's **User Settings**, go to **System**, then **Keybinds**, and click **Add a Keybind**.
2. Pick an action, such as Toggle Mute, Toggle Deafen or Push to Talk.
3. Press your combination, for example <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F10</kbd>.
4. GNOME asks once to allow the shortcut. Click **Add**.

Change the keys whenever you want on the same screen; GNOME asks again for the new combination.

> [!TIP]
> For push-to-talk, a single key without modifiers (<kbd>Pause</kbd>, or <kbd>F13</kbd> to <kbd>F24</kbd>) keeps both press and release reliable.

On Wayland, Discord records only combinations the portal can represent: one main key plus optional modifiers. Mouse buttons cannot be global shortcuts there.

## Compatibility

| Component | Tested with |
| --- | --- |
| Discord | 1.0.168 (Electron 44) |
| Vencord | 1.15.15 |
| GNOME | 50.5 (mutter 18, xdg-desktop-portal-gnome 50) |
| KDE Plasma, Hyprland | Not tested. The portal path is the same, the release behavior may differ. |

## Limits

- Release detection relies on GNOME's key repeat (500 ms, then every 30 ms by default). With key repeat turned off, push-to-talk ends about 1.3 s after the press even while you hold it.
- When the release is lost, push-to-talk stops up to about 1.3 s after you let go.
- The live checks covered toggle mute; push-to-talk is covered by the state-machine tests.
- Soundboard hold stays off the portal on Linux. That is Discord's own choice.
- The patches target Discord's minified code and can break with Discord updates. Run `check-patches.mjs` before you rebuild.

## FAQ

<details>
<summary><b>Which desktops does it support?</b></summary>
<br>

It was tested only on GNOME 50.5 with Discord 1.0.168 and Vencord 1.15.15. KDE Plasma and Hyprland are not tested: the portal path is the same, but the release behavior may differ.

</details>

<details>
<summary><b>Do I have to use specific keys?</b></summary>
<br>

No. The plugin does not hardcode any key. You choose the combination in Discord's own Keybinds screen, and the fix applies to whatever you record there.

</details>

<details>
<summary><b>What does it do outside Wayland, on Vesktop or in the browser?</b></summary>
<br>

Nothing. The fix only acts on Linux with Wayland, when Discord registers the keybind through the portal. The folder suffix `.discordDesktop` limits the plugin to the Discord desktop app, the only place where Discord's native keybind module exists.

</details>

<details>
<summary><b>Does the re-registration bring GNOME's permission prompt back?</b></summary>
<br>

No. Re-registrations only happen while a shortcut is being held, and in the measurements they did not reopen GNOME's dialog. GNOME asks again when you record a new combination in the Keybinds screen.

</details>

<details>
<summary><b>Does it send or store any data?</b></summary>
<br>

No. The plugin code makes no network request and saves nothing. It runs in the renderer only, with no native code and no new dependency, and it changes nothing unless Discord registers the keybind through the Wayland portal.

</details>

<details>
<summary><b>Can I use mouse buttons or the soundboard hold?</b></summary>
<br>

No. On Wayland, Discord records only one main key plus optional modifiers, so mouse buttons cannot be global shortcuts. Soundboard hold stays off the portal on Linux, which is Discord's own choice.

</details>

<details>
<summary><b>What happens when Discord updates?</b></summary>
<br>

The patches target Discord's minified code and can break. Run `check-patches.mjs` before you rebuild: it applies the patches to the Discord build that discord.com serves right now.

</details>

## Development

From the root of your Vencord checkout:

```sh
# one test case per independent path of every function in logic.ts
pnpm exec esbuild src/userplugins/waylandKeybinds.discordDesktop/logic.test.ts \
  --bundle --platform=node --format=esm --outfile=/tmp/wk-test.mjs
node --test /tmp/wk-test.mjs

# apply the patches to the Discord build that discord.com serves right now
node src/userplugins/waylandKeybinds.discordDesktop/check-patches.mjs
```

| File | What lives there |
| --- | --- |
| [`logic.ts`](logic.ts) | The pure logic, with no Vencord imports: how each keybind is dispatched, the press and release state machine, the trigger comparison |
| [`logic.test.ts`](logic.test.ts) | The tests for `logic.ts` |
| [`patches.ts`](patches.ts) | The patches on Discord's keybind registration, shared by the plugin and by `check-patches.mjs` |
| [`index.ts`](index.ts) | The plugin itself. It connects the patches to the logic and falls back to Discord's original behavior if anything throws |
| [`discord.ts`](discord.ts) | Access to Discord's native module and to its Keybinds store |
| [`about.tsx`](about.tsx), [`copy.ts`](copy.ts) | The info panel and its text in English, Portuguese and Spanish |
| [`check-patches.mjs`](check-patches.mjs) | The patch check against the live Discord build |

The design notes, measurements and acceptance criteria (in Portuguese) are in [`specs/2026-11-01-wayland-keybinds.md`](specs/2026-11-01-wayland-keybinds.md).

## Author

Made by **Evandro Fonseca Junior**. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/evandrodevbr/).

<p>
  <a href="https://www.linkedin.com/in/evandrodevbr/"><img src="https://img.shields.io/badge/LinkedIn-evandrodevbr-7BD88F?style=flat-square&labelColor=1C1E24" alt="LinkedIn: evandrodevbr"></a>
  <a href="https://evandro.dev.br"><img src="https://img.shields.io/badge/site-evandro.dev.br-3A3E47?style=flat-square&labelColor=1C1E24" alt="Site: evandro.dev.br"></a>
  <a href="https://git.evandro.dev.br/evandro"><img src="https://img.shields.io/badge/Gitea-evandro-3A3E47?style=flat-square&labelColor=1C1E24" alt="Gitea: evandro"></a>
  <a href="https://github.com/edevbr"><img src="https://img.shields.io/badge/GitHub-edevbr-3A3E47?style=flat-square&labelColor=1C1E24" alt="GitHub: edevbr"></a>
</p>

Found a bug, or did a Discord update break the patches? [Open an issue on Gitea](https://git.evandro.dev.br/evandro/vencord-wayland-keybinds/issues).

## License

GNU GPL v3. See [`LICENSE`](LICENSE).

---

<p align="center">
  <b>WaylandKeybinds</b> by Evandro Fonseca Junior, under GPL-3.0
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/evandrodevbr/">LinkedIn</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://evandro.dev.br">evandro.dev.br</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://git.evandro.dev.br/evandro">Gitea</a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/edevbr">GitHub</a>
</p>

<p align="center">
  <sub>Questions? Message me on <a href="https://www.linkedin.com/in/evandrodevbr/">LinkedIn</a>.</sub>
</p>
