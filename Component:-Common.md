### General information
**Author:** PhILoX, Timi007  
**Description:**  
Adds general functions including PBW ACE arsenal fix and chat commands for logged in admins.  

### Requirements
* [Main](../wiki/Component:-Main)
* ACE (ace_common)

### Admin chat commands

| Command                                              | Example                  | Description                                                                                                                                      |
| ---------------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| #adveng                                              | #adveng                  | Promote yourself to advanced engineer                                                                                                            |
| #adveng getName                                      | #adveng getName          | Promotes the player in front of you to an advanced enginner ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                   |
| #adveng *nickName*                                   | #adveng Timi007          | Promotes someone else to advanced engineer                                                                                                       |
| #doctor                                              | #doctor                  | Promote yourself to doctor                                                                                                                       |
| #doctor getName                                      | #doctor getName          | Promotes the player in front of you to a doctor ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                               |
| #doctor *nickName*                                   | #doctor Timi007          | Promotes someone else to doctor                                                                                                                  |
| #eng                                                 | #eng                     | Promote yourself to engineer                                                                                                                     |
| #eng getName                                         | #eng getName             | Promotes the player in front of you to an engineer ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                            |
| #eng *nickName*                                      | #eng Timi007             | Promotes someone else to engineer                                                                                                                |
| #heal                                                | #heal                    | Heal yourself                                                                                                                                    |
| #heal getName                                        | #heal getName            | Heals the person in front of you ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                                              |
| #heal *nickName*                                     | #heal Timi007            | Heal someone else                                                                                                                                |
| #healall                                             |                          | Heal all players                                                                                                                                 |
| #medic                                               | #medic                   | Promote yourself to medic                                                                                                                        |
| #medic getName                                       | #medic getName           | Promotes the player in front of you to a medic ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                                |
| #medic *nickName*                                    | #medic Timi007           | Promotes someone else to medic                                                                                                                   |
| #repair                                              |                          | Repairs vehicle in front of player ([cursorObject](https://community.bistudio.com/wiki/cursorObject)) or the vehicle the player is currently in. |
| #teleport *nickName*                                 | #teleport Timi007        | Teleports you to the given player                                                                                                                |
| #teleport *nickName*~*nickNameTo*                    | #teleport Timi007~PhILoX | Teleports nickNameA to nickNameB                                                                                                                 |
| #zeus                                                | #zeus                    | Promote yourself to zeus                                                                                                                         |
| #zeus getName                                        | #zeus getName            | Promotes the player in front of you to a zeus ([cursorObject](https://community.bistudio.com/wiki/cursorObject))                                 |
| #zeus *nickName*                                     | #zeus Timi007            | Promotes someone else to zeus                                                                                                                    |
| #markers save [profile&#124;game&#124;mission]       | #markers save            | Saves all user created markers for the lifetime of profile (default), game session, or mission session.                                          |
| #markers load [profile&#124;game&#124;mission]       | #markers load            | Loads previous saved markers from the profile (default), game session, or mission session.                                                       |
| #markers undo                                        | #markers undo            | Undo last loaded markers.                                                                                                                        |
| #markers deletesave [profile&#124;game&#124;mission] | #markers deletesave      | Deletes the save from the profile (default), game session, mission session.                                                                      |