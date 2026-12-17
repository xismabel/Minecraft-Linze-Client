LINZE CLIENT - Minecraft 1.8.9 (Forge) and 1.21.11 (Fabric)
===========================================================

Keep all files in this folder together:
  Linze Launcher.exe
  1.8.9\LinzeClient-1.8.9.jar
  1.21.11\LinzeClient-1.21.11.jar

Sharing: send "Linze Launcher.exe", this file and the "1.8.9" and "1.21.11" folders.
The other folders are not needed to play.

EASY WAY: open "Linze Launcher.exe"
-----------------------------------
If Windows shows "Windows protected your PC", click "More info" -> "Run anyway".

1. Pick a version:
     1.8.9 — Linze Client (Forge)
     1.21.11 — Linze Client (Fabric)
   Each version has its own game folder, so mods and settings never mix:
     %appdata%\.minecraft\profiles\1.8.9
     %appdata%\.minecraft\profiles\1.21.11

2. Pick a mode:
   Official account  (you own Minecraft Java)
     - Click "INSTALL & OPEN MINECRAFT LAUNCHER".
     - In the Minecraft Launcher pick "Linze Client 1.8.9" or "Linze Client 1.21.11" and press Play.
   Cracked / Offline  (no account needed, offline/cracked servers only)
     - Type a name, or press "Random", then click "LAUNCH".

In JVM arguments we recommend: -XX:+UseG1GC -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:MaxGCPauseMillis=50

The first launch of a version downloads Minecraft + its loader (1.8.9: about 200 MB, 1.21.11: about 500 MB),
so give it a few minutes.

IN GAME
-------
Right Ctrl     = open the menu (ClickGUI)
Settings       = 1.21.11: right-click a module to open/close its settings, middle-click to set its key
HUD Editor     = button in the menu: drag widgets, arrow keys nudge, type X/Y values
Accounts       = button on the title screen / multiplayer screen, or the Accounts / Configs tab (cracked alts)
1.21.11 only: click a slider's value to type a number (Enter = apply, Esc = cancel)

MANUAL INSTALL (without the launcher)
-------------------------------------
1.8.9:   install Forge 1.8.9 (11.15.1.2318), copy LinzeClient-1.8.9.jar into its mods folder.
1.21.11: install Fabric loader 0.20.1 for 1.21.11, copy LinzeClient-1.21.11.jar into its mods folder.
         (Fabric API is already inside the jar.)

Cracked skin (1.21.11): in the launcher, Cracked/Offline mode, type a username or pick a PNG under "Skin". Only you see it. In game: .skin <name|reset>, .help lists all commands.
Emote wheel: hold B. Panic: bind the Panic module to a key.
