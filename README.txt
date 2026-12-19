Battle Speed 0.2.3 for Dawn of War IV

Pause or adjust battle speed from 1x to 16x in solo campaign missions
and skirmishes against the AI.

INSTALLATION

1. Install the BepInEx Pack for Dawn of War IV and launch the game once.
   https://www.nexusmods.com/warhammer40000dawnofwariv/mods/2
2. Close the game.
3. Extract the BepInEx folder from this ZIP into the folder that contains
   DawnOfWar4.exe. Allow it to merge with the existing BepInEx folder.
4. Launch the game and start a solo battle.

CONTROLS

= (without Shift)     Open or close the Battle Speed panel
Num /                 Tactical pause / resume at the previous speed
Num *                 Switch between StartingSpeed and QuickSpeed
Left Arrow            Slow down one step while the panel is open
Right Arrow           Speed up one step while the panel is open
Shift + Left/Right    Choose the starting speed for future battles

Speeds are 1x, 2x, 4x, 8x and 16x. The selected speed stays active when you
close the panel. Closing it returns the arrow keys to the camera. Select 1x
to resume normal speed.

With the panel open, press Left at 1x to pause and Right to resume.
Num / also works with the panel closed. Tactical pause holds simulation at
0x by default while keeping the battlefield view open. At 0x the mod refreshes
the selection panel and makes the new selection available to battle inputs.
Selection changes and orders still enter the game's own queue, which advances
on resume. Use Num / or Right to resume at your previous speed.

To try issuing orders in slow motion, set TacticalPauseSpeed = 0.01 under
[Battle] in the config, then launch the game. The simulation will advance
at 1% speed, so selection and orders can be processed on game ticks. Try a
higher value if selection still takes too long. Values from 0 through 0.1
are accepted. Set it back to 0 for a full freeze.

If the paused selection refresh is unavailable, speed controls and the
tactical pause remain available. The game's usual selection panel updates
resume with the simulation. Version 0.2.3 supports the selection context
menu used by Dawn of War IV Patch 1 (Steam build 27288060).

Each solo battle starts at 1x by default. Hold Shift while using the arrows
in the panel to save a different starting speed. The new value sets your
QuickSpeed return speed immediately and the opening speed in later battles.
The panel stays closed when a battle starts.

CONFIGURATION

With DoW4 MCM 0.5.4 on Patch 1, open MODS in the main menu and choose DoW IV Battle
Speed. Pick starting and quick speeds, set the tactical pause rate, and
edit keyboard shortcuts there. Starting speed sets the opening speed
of the next solo battle. The in-battle panel and config file also work
with a normal BepInEx installation.

The old F6 and F7 defaults migrate from version 0.1.9 configs. Later custom
assignments are preserved.

After the first launch, close the game and edit
BepInEx/config/local.dow4.battlespeed.cfg. ToggleKey, TacticalPauseKey and
QuickSpeedKey are in Controls. Set DecreaseSpeedKey and IncreaseSpeedKey to
step through the same speeds as the panel arrows while the panel is closed.
At 1x, slowing further pauses the battle. Speeding up from pause resumes
the previous speed. Both step shortcuts start disabled. Use None to turn
off a shortcut. Battle Speed
checks the bindings active in the current battle after the game applies your
remaps. If F11 or F12 is blocked, free the game's Select Prod 3 or Select
Research shortcut in the active game preset. You can also set
AllowConflictingShortcuts = true in Controls to share a key with the game.
Both actions can run when a key is shared.

StartingSpeed and QuickSpeed are in Battle. Both accept 1, 2, 4, 8 and 16.
If the two values match, QuickSpeed uses 1x as its alternate speed, or 2x
when StartingSpeed is 1x.

UNINSTALLATION

Close the game and remove DoW4BattleSpeed from BepInEx/plugins.
