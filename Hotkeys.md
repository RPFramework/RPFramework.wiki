Description
===========

The hotkey core module allows mission makers to easily bind an execution of a statement to a specific key by using the correspondant [DIK Key](https://community.bistudio.com/wiki/DIK_KeyCodes).


# Functions
<br>

***
### fn_addHotkey.sqf <br>
#### Arguments:
  1 - [Direct Input Keyboard Code](https://community.bistudio.com/wiki/DIK_KeyCodes) `<Int>`<br>
  2 - Statement to execute `<Code>`<br>
<br>
#### Return:<br>
1 - ID of the event handler `<Int>`<br>
<br>
<br>

#### Description:

<br>
The function allows to bind a code statement to a DIK Key, by formatting a statement, which will call the code specified in the arguments, and will add an exitWith condition that will be triggered if the key pressed by the user is not equal to the one specified in the first argument of this function.
<br>
<br>
<br>
<br>

***
### fn_initHotkeys.sqf

#### Arguments:
None
<br>
#### Return:
None
<br>
<br>

#### Description:
<br>
This file will be mainly used for default key bindings.
<br>
<br>
<br>
<br>

***
#### fn_removeHotkey.sqf

#### Arguments:
  1 - Display Event Handler ID `<Int>`
<br>

#### Return:
None
<br>
#### Description:
<br>
The function will just remove the Display Event Handler specified by the first parameter