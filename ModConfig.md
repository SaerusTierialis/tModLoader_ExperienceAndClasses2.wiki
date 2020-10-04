## Table of Contents
- [Overview](#overview)
- [Client-Side vs Server-Side](#client-side-vs-server-side)
  * [Client-Side](#client-side)
  * [Server-Side](#server-side)
- [Changing Server-Side Settings](#changing-server-side-settings)
- [Progress](#progress)

## Overview
This mod makes use of tML's ModConfig system. You can view and edit these settings by clicking the gear icon in the mod list or from within the global settings menu. ModConfigs can even be changed during gameplay.

## Client-Side vs Server-Side
There are two sets of ModConfig settings: client-side and server-side. 

### Client-Side
Settings in the client-side ModConfig page will only affect you. Each player can have their own unique client-side settings during multiplayer. These settings tend be cosmetic preferences and the like.

### Server-Side
These settings are controlled by the server and synced between all players during multiplayer mode. Note that these settings are also used during singleplayer mode (in that case, you are essentially both the client and the server). These settings affect gameplay and include options for global experience rates, various limits, toggles for certain systems, etc.

## Changing Server-Side Settings
By default, server-side settings can only be changed in the main screen or during singleplayer mode. Changes made this way will be used the next time you host multiplayer. To make changes during multiplayer sessions, you must use the password system. First, set a password in your client-side settings. Second, enter the world in single player mode - this will set that world's password to your client password. Third, host the world for multiplayer (from the game client or from console, both work). Now, any player who's client password matches the world password will be allowed to make changes to the server-side settings during multiplayer sessions. To change the password, simply reenter the world in singleplayer with a new client password. To disable access, set the password to blank/empty.

## Progress
- [ ] add password system from 1.9.x
- [ ] add server-side configs for each cap (e.g., max dodge)