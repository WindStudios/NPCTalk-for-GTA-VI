[README.md](https://github.com/user-attachments/files/36650300/README.md)
# NPC Talk

**Hold a key, speak into your microphone, and the NPC in front of you answers out loud.**

NPC Talk is a story-mode mod for GTA VI on PC, built as a [ViceHook](https://github.com/0x000NULL/vicehook) plugin and made for the VODKA launcher. You can say anything: every reply is written by an AI, in character, and spoken from where the NPC is standing.

> **Status: early version.** It loads, picks NPCs and records in the real game. NPC actions and most of the AI and voice services have only been tested in a simulator so far. Bug reports are welcome.

## Features

- **Push to talk** with a key, mouse button or controller button
- **NPCs with personality**: each one gets a name, job, mood and quirk, and remembers your conversation
- **NPCs react**: they can follow you, walk off, run, put their hands up or attack, depending on what you say
- **3D voice and subtitles**
- **Many languages**: NPCs answer in the language you speak, if the voice you use supports it
- **Your choice of AI**: Groq, Gemini, any OpenAI-compatible service, or models on your own PC
- **Your choice of voice**: Windows, Groq Orpheus, Fish Audio, Gemini or Kokoro
- **Careful with the game**: mission characters, people in vehicles and shop staff can talk, but are never told to walk anywhere

## Requirements

- Windows 10 or 11 and a microphone
- [ViceHook](https://github.com/0x000NULL/vicehook/releases) 0.20.0 or newer
- An API key for an AI service (a free Groq key works), or AI models running on your own PC

## Install

1. Install ViceHook with its own installer.
2. Download the latest zip from **Releases**.
3. Copy `NpcTalk.asi` and the `NpcTalk` folder into the `mods` folder that contains `ViceHook.dll`:

   ```
   mods\ViceHook.dll
   mods\NpcTalk.asi
   mods\NpcTalk\settings.ini
   ```

4. Create a key at https://www.google.com/url?sa=i&source=web&rct=j&url=https://aistudio.google.com/docs&ved=2ahUKEwjY6fuWrOWYAxWTgv0HHRM8KcQQy_kOegYIAggDEAQ&opi=89978449&cd&psig=AOvVaw1Y-SpjODNWwpuGry9jT0e2&ust=1797971569458000  and put it after `api_key =` in `settings.ini`.
5. In the game, press **F4** > Plugins > NPC Talk > **Test the AI and the voice**.

**Updating:** replace only `NpcTalk.asi`, so you keep your settings.

## How to play

Look at someone nearby, hold **N**, talk, and let go.

## Settings

Everything is in `mods\NpcTalk\settings.ini`. After a change, choose **Reload settings** in the F4 menu.

| Setting | What it does |
|---|---|
| `talk_key` | Key you hold to talk (default `N`) |
| `pad_button` | Controller button you hold to talk |
| `talk_range` | How close you must be, in metres |
| `hear_range` | How far away you can hear an NPC, in metres |
| `npc_actions` | `0` makes NPCs talk only |
| `device` | Part of your microphone's name, if Windows picks the wrong one |
| `language` | A code such as `en` or `tr`; empty detects it |

### Better voices

Set `provider` under `[voice]`:

| `provider` | Voice | Needs |
|---|---|---|
| `windows` | Windows voices (default) | Nothing |
| `openai` | Any OpenAI-compatible service, such as Groq Orpheus or Kokoro on your own PC | `tts_url`, `tts_model`, voice names |
| `fish` | Fish Audio | `fish_key`, voice IDs |
| `gemini` | Google Gemini | `gemini_key` |
| `none` | Subtitles only | Nothing |

If an online voice reaches its limit, the mod uses your backup voice or the Windows one.

Free plans have limits and age rules that can change, so check each service's terms.

## Privacy

- The microphone is only open while you hold the talk key.
- Your recording and the conversation are sent to the AI services you choose. With local models, they stay on your PC.
- **Never share or upload your own `settings.ini`.** It contains your API keys.

## Problems

| What happens | Try this |
|---|---|
| Nothing appears in the F4 menu | Look for `NpcTalk.asi` in `mods\ViceHook.log` |
| "The microphone is silent" | Check the input device in Windows, or set `device` |
| "Unsupported language" | Use a code such as `en`, not `English` |
| Subtitles but no voice | Install a Windows voice for that language |
| "Rate limit reached" | Wait, or use another service |

When you report a bug, include the NPC Talk lines from `ViceHook.log` and hide your keys in screenshots.

## Build from source

You need MinGW-w64 (Linux, WSL or MSYS2) and the `SDK` folder from a ViceHook release zip.

```sh
cd source
SDK=/path/to/SDK ./build.sh
```

The result is `build/NpcTalk.asi`.

## Credits

- [ViceHook](https://github.com/0x000NULL/vicehook) by Ethan Aldrich (MIT)
- GTA VI NativeDB data from ScriptHook VI (CC BY 4.0)
- [JSON for Modern C++](https://github.com/nlohmann/json) by Niels Lohmann (MIT)
- Code written with the help of Claude

See `NOTICE.md` for the full notices.

## Disclaimer

This is an unofficial fan project for offline story mode. It is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. It contains no game files and does not include or link to the game.
