# Component: Common

### General information
**Author:** PhILoX, Timi007  
**Description:**  
Adds general functions including grasscutter and PBW ACE arsenal fix.  
Also adds chat commands for logged in admins.  
Removes all Snakes.

### Requirements
* [Main](/Component:-Main)
* ACE (ace_common, ace_interact_menu)

### CBA Settings/Keybinding Options
* Add grass cutter to ACE interaction menu [Requires mission restart!]
* Change size of the grass cutter [live-updating]

### Admin chat commands

| Command                           | Example                       | Description                                                                                                                                      |
|-----------------------------------|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| #adveng                           | #adveng                       | Promote yourself to advanced engineer                                                                                                            |
| #adveng getName                   | #adveng getName               | Promotes the player in front of you to an advanced enginner ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                   |
| #adveng *nickName*                | #adveng nickName              | Promotes someone else to advanced engineer                                                                                                       |
| #doctor                           | #doctor                       | Promote yourself to doctor                                                                                                                       |
| #doctor getName                   | #doctor getName               | Promotes the player in front of you to a doctor ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                               |
| #doctor *nickName*                | #doctor nickName              | Promotes someone else to doctor                                                                                                                  |
| #eng                              | #eng                          | Promote yourself to engineer                                                                                                                     |
| #eng getName                      | #eng getName                  | Promotes the player in front of you to an engineer ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                            |
| #eng *nickName*                   | #eng nickName                 | Promotes someone else to engineer                                                                                                                |
| #heal                             | #heal                         | Heal yourself                                                                                                                                    |
| #heal getName                     | #heal getName                 | Heals the person in front of you ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                                              |
| #heal *nickName*                  | #heal nickName                | Heal someone else                                                                                                                                |
| #healall                          |                               | Heal all players                                                                                                                                 |
| #medic                            | #medic                        | Promote yourself to medic                                                                                                                        |
| #medic getName                    | #medic getName                | Promotes the player in front of you to a medic ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                                |
| #medic *nickName*                 | #medic nickName               | Promotes someone else to medic                                                                                                                   |
| #repair                           |                               | Repairs vehicle in front of player ([cursorObject](https://community.bistudio.com/wiki/cursorObject)) or the vehicle the player is currently in. |
| #teleport *nickName*              | #teleport nickName            | Teleports you to the given player                                                                                                                |
| #teleport *nickName*~*nickNameTo* | #teleport nickNameA~nickNameB | Teleports nickNameA to nichNameB                                                                                                                 |
| #zeus                             | #zeus                         | Promote yourself to zeus                                                                                                                         |
| #zeus getName                     | #zeus getName                 | Promotes the player in front of you to a zeus ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                                 |
| #zeus *nickName*                  | #zeus nickName                | Promotes someone else to zeus                                                                                                                    |