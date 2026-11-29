# Neat F2P

Open-source codebase for the Neat F2P project, a new RSC private server featuring authentic, F2P-only gameplay.

https://www.neatf2p.com

## Info

-   Based on Open RSC's Core Framework with Few or No Added Changes
-   Open Source (Game & Website) Forever
-   F2P Mode Enabled (Forever) - Only F2P Areas, Features, Items, Quests, Spells, Prayers, Etc.
-   1 Page Bank (Authentic F2P Behavior)
-   1x EXP Rates
-   Play with RSC+, WinRune or Web Client
-   Skip Tutorial Option Enabled
-   Max 2 Characters Logged In At Once
-   No QOL - Straight RSC
-   No Global Chat or Kill Feed
-   No Transfers From Other Servers
-   No Cheating
-   Launched Saturday, February 24th, 2024

## Differences From Open RSC's Core Framework

There are several differences between Neat F2P and Core Framework. Changes tied to issue and merge request (MR) numbers exist because those MRs have not been merged and/or Open RSC has no timetable for putting them on their `stable` branch, so they had to be applied manually to the Neat F2P codebase.

-   `server_name` is customized
-   `member_world` = `false`
-   `can_feature_membs` = `false`
-   `MAX_PLAYERS_PER_IP` = `2`
-   `pidless_catching` = `false`
-   `shuffle_pid_order` = `false`
-   `want_packet_register` = `false` (in-game characters are created on our site)
-   `want_pcap_logging` = `false` (this may be temporary, not sure if we need these logs)
-   `log4j*.xml` files have the `CatchAllAppender` removed, which prevents `.log.gz` files from being generated every time a player connects
-   The `players` table has a new column, `websiteUserId` for linking players to website accounts.
-   There is logic in `LoginRequest.java` to prevent normal accounts from logging in in such a way that exceeds the log in limit (`MAX_PLAYERS_PER_IP`), if they have the same IP that an admin or mod recently logged in. This prevents me (Beast Fable) and other mods from logging into 3 or more normal accounts just because I am an admin.
-   Varrock, Al Kharid and Rimmington general stores have 1 stock of the black 2 hander, scimitar and axe, respectfully.
- There are more changes from Open RSC, for which I submitted merge requests for but have not been merged yet. If at some point these changes become merged and put into the stable branch of core-framework, their commits should be reverted from this repository. They are:
  - `CF-3573` - Range escape bug fix - Range stops when the target was in combat and just left, until they can be re-attacked
  - `CF-3597` - Players mining in the wilderness can now be attacked by other players
  - `!3804` - Protect both players engaged in PvP combat from being attacked by NPCs if the other player retreats
  - `!4046` - Fix Draynor Village spider and rat spawns
  - `!4112` - Stop AFK timer from waking the player
  
## Tribute

-   Logg, for helping with my questions
-   My friends - Sno, Zeph, Zhiguli, Bank Greeter, Komis and others - for showing so much interest in the project early on.
-   My YouTube subscribers, for helping with RSC F2P history questions.
-   Jagex, for releasing RuneScape with a F2P mode.
