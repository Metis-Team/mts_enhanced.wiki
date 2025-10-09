### General information
**Author:** PhILoX, Timi007  
**Description:**  
Adds chat commands.  

### Requirements
* [Main](../wiki/Component:-Main)
* [Common](../wiki/Component:-Common)

### Chat commands

> [!TIP]
> There are multiple options on how to executing a chat command on the player in front of you. Either write a space and `getName`, `-`, or `cursor` after the command. The player in front of you is found using [cursorObject](https://community.bistudio.com/wiki/cursorObject).

#### ACE functions

| Command                              | Example         | Description                                                  |
| ------------------------------------ | --------------- | ------------------------------------------------------------ |
| #adveng                              | #adveng         | Promote yourself to advanced engineer.                       |
| #adveng [getName&#124;-&#124;cursor] | #adveng getName | Promote the player in front of you to an advanced engineer.  |
| #adveng *nickName*                   | #adveng Timi007 | Promote the player with the given name to advanced engineer. |
| #doctor                              | #doctor         | Promote yourself to doctor.                                  |
| #doctor [getName&#124;-&#124;cursor] | #doctor -       | Promote the player in front of you to a doctor.              |
| #doctor *nickName*                   | #doctor Timi007 | Promote the player with the given name to doctor.            |
| #eng                                 | #eng            | Promote yourself to engineer.                                |
| #eng [getName&#124;-&#124;cursor]    | #eng cursor     | Promote the player in front of you to an engineer.           |
| #eng *nickName*                      | #eng Timi007    | Promote the player with the given name to engineer.          |
| #heal                                | #heal           | Heal yourself.                                               |
| #heal [getName&#124;-&#124;cursor]   | #heal -         | Heal the person in front of you.                             |
| #heal *nickName*                     | #heal Timi007   | Heal the player with the given name.                         |
| #healall                             | #healall        | Heal all players.                                            |
| #medic                               | #medic          | Promote yourself to medic.                                   |
| #medic [getName&#124;-&#124;cursor]  | #medic getName  | Promote the player in front of you to a medic.               |
| #medic *nickName*                    | #medic Timi007  | Promote the player with the given name else to medic.        |

#### Markers

| Command                                              | Example             | Description                                                                                             |
| ---------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------- |
| #markers save [profile&#124;game&#124;mission]       | #markers save       | Saves all user created markers for the lifetime of profile (default), game session, or mission session. |
| #markers load [profile&#124;game&#124;mission]       | #markers load       | Loads previous saved markers from the profile (default), game session, or mission session.              |
| #markers undo                                        | #markers undo       | Undo last loaded markers.                                                                               |
| #markers deletesave [profile&#124;game&#124;mission] | #markers deletesave | Deletes the save from the profile (default), game session, mission session.                             |

#### Misc

| Command                            | Example                  | Description                                                                           |
| ---------------------------------- | ------------------------ | ------------------------------------------------------------------------------------- |
| #repair                            | #repair                  | Repairs the vehicle in front of the player or the vehicle the player is currently in. |
| #teleport *nickName*               | #teleport Timi007        | Teleports you to the given player.                                                    |
| #teleport *nickName*~*nickNameTo*  | #teleport Timi007~PhILoX | Teleports *nickNameA* to *nickNameB*.                                                 |
| #zeus                              | #zeus                    | Promote yourself to Zeus.                                                             |
| #zeus [getName&#124;-&#124;cursor] | #zeus cursor             | Promote the player in front of you to Zeus.                                           |
| #zeus *nickName*                   | #zeus Timi007            | Promote the player with the given name to Zeus.                                       |