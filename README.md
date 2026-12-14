# Broken Sword Reforged Access

An accessibility mod that makes Broken Sword – Shadow of the Templars: Reforged (Steam and GOG, Windows) fully playable for blind players. Everything the game shows is spoken through your screen reader, and you play the whole game with the keyboard or a game controller.

Mod developer: Lirin's Workshop.

## Download

Get the newest BrokenSwordReforgedAccess zip (currently 1.1.0) from the Releases page of this repository. It contains:

- BS1RAccessSetup.exe, the installer. It finds the game through Steam or GOG, installs the mod and can remove it again. It only adds files to the game folder; the game's own files and your saves are never changed.
- readme.html, the full manual in all 12 languages of the game, with every key and button.

Close the game, run the installer, press Install, then start the game as usual, from Steam or GOG. You will hear "Broken Sword Reforged accessibility loaded".

## What the mod does

- Speaks every menu, option, save slot, hint, the story recap, Dialogue History, documents, tutorials, the credits, and every subtitle line with the speaker's name.
- Gives names to things the game shows only as pictures: inventory items, conversation topics and actions.
- Full keyboard play: the arrow keys move between the places, people and exits in a room, with directions from George ("left", "further away", "here"), and Enter acts. Inventory, combining, conversations and every menu work from the keyboard.
- Full controller play through the game's own controller support, with extra buttons to move between places and people, and spoken button hints for the connected controller type (Xbox, PlayStation, Nintendo, Steam Deck).
- Audio descriptions of movies, cutscenes, places and people, on request or in the pauses between spoken lines.
- Spoken warnings at the timed dangers, so every puzzle can be solved without sight.
- Works in all 12 languages of the game, using the game's own text; the mod's own texts and descriptions are translated into every one of them.

## Requirements

- Broken Sword – Shadow of the Templars: Reforged from Steam (version 1.1.11) or GOG (version 1.1.8), on 64-bit Windows. With any other version of the game, the mod says that this version is not supported and stays switched off.
- A screen reader such as NVDA or JAWS. Without one, the mod speaks with the Windows voice (SAPI).

## Problems and suggestions

Open an issue in this repository and describe what you were doing. The mod writes a log of everything it spoke and every key you pressed to A11y\a11y.log in the game folder; attaching it helps a lot.

## Credits and licenses

- Broken Sword – Shadow of the Templars: Reforged is made by Revolution Software. This mod is not made, endorsed or supported by Revolution Software. You need your own copy of the game.
- Screen reader speech uses Tolk by Davy Kager (https://github.com/ndarilek/tolk, GNU LGPL 3.0) and the NVDA Controller Client by NV Access (GNU LGPL 2.1). Both are shipped unmodified as separate DLLs.
- Function hooking uses MinHook by Tsuda Kageyu (BSD 2-Clause license). Its copyright notice and license are in THIRD-PARTY-NOTICES.txt in this repository.
