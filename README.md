# AoE2 DE - Personalised Displayed Hotkeys

Shows your own hotkey on every in-game icon in **Age of Empires II: Definitive Edition**, so you can learn them while you play.

<img width="510" height="258" alt="Game icons with hotkey letters shown on them" src="https://github.com/user-attachments/assets/07c0987b-487a-4385-80c7-f9f4a6cf6a8d" />

It's a normal mod and safe for ranked. Everyone's hotkeys are different, so a small tool that comes with the mod puts yours on the icons.

## Get started

You need a Windows PC with Age of Empires II: Definitive Edition.

**1. Get the mod.** In the game, open **Mods**, search for **Personalised Displayed Hotkeys** and subscribe. Then close the game.

**2. Put your hotkeys on it.** Pick whichever is easier.

- **Ask Claude to do it.** Open the [Claude desktop app](https://claude.ai/download), go to the **Code** tab (any paid Claude plan has it), then paste this in and send it:

  ```
  Set up the AoE2 Personalised Displayed Hotkeys mod with my own hotkeys.
  Read https://github.com/Ashley-Pettit/Aoe2-Personalised-Displayed-Hotkeys and follow the "Notes for Claude" section.
  ```

- **Or do it yourself.** Follow [Set it up by hand](#set-it-up-by-hand) below.

**3. Turn it on.** Open the game, go to **Mods** and switch on **Personalised Displayed Hotkeys [CORE]**. Then restart the game.

**Changed a hotkey later?** Do step 2 again.

## Something look wrong?

Most icons are covered. If a new unit or tech is missing or has the wrong letter, [tell me here](https://github.com/Ashley-Pettit/Aoe2-Personalised-Displayed-Hotkeys/issues) and I'll fix it.

---

# The nerdy bit

Everything below is for people who want to do it by hand or know how it works.

> **Heads up:** `PersonaliseHotkeys.exe` in this repository is an empty file at the moment, so don't download it from here. Use the copy that comes inside the mod, called `Install Hotkeys.txt`.

## Set it up by hand

1. Open File Explorer and go to `C:\Users\<you>\Games\Age of Empires 2 DE\<steam id>\mods\subscribed`.
2. Open the folder for **Personalised Displayed Hotkeys**.
3. In File Explorer, choose **View > Show > File name extensions** so you can see the end of each file name.
4. Rename `Install Hotkeys.txt` to `Install Hotkeys.exe`, and say **Yes** to the warning.
5. Double-click it, pick your profile and press **GO**.
6. When it says it's done, start the game.

If it asks for your hotkeys file, it's called `Base.hkp`. Look in `C:\Users\<you>\Games\Age of Empires 2 DE\<steam id>\profile\<YourProfile>`.

## Notes for Claude

If someone asked you to set this up for them, do it in this order:

1. Check they're on Windows, the game is closed and they've subscribed to the mod.
2. Find the mod's folder under `%USERPROFILE%\Games\Age of Empires 2 DE\<steam id>\mods\subscribed`. There can be more than one `<steam id>` folder, so ask if you can't tell which is theirs.
3. Copy `Install Hotkeys.txt` to `Install Hotkeys.exe` in the same folder. It has to stay in the mod's folder.
4. Start it, and let them pick their profile and press **GO**. If Windows shows a warning, let them decide. Don't turn off or work around Windows security.
5. If `Install Hotkeys.txt` isn't there, stop and tell them. Don't use the `.exe` in this repository, because it's empty.
6. Tell them to switch the mod on in the game and restart it.

## How it works

The tool reads your hotkey setup from `Base.hkp` and draws each key on the matching icon. Icons have been matched to units, techs and buildings by hand. It only changes pictures in the game's menus.
