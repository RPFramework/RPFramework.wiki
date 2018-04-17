Adding hotkeys happens by adding a display eventhandler.

Hotkeys are currently located in the init.sqf file of RPFramework. You should add your hotkeys there, or your module could add them in its init function.

Briefly, just add `case yourDIKcode: {};` into the `switch (_this select 1) do {}` statement.

You can find a list of DIK codes over [here](https://community.bistudio.com/wiki/DIK_KeyCodes).

```javascript
(findDisplay 46) displayAddEventHandler ["KeyDown", {
	switch (_this select 1) do {
		case ((missionConfigFile >> "RPF_Config" >> "interactionKey") call BIS_fnc_getCfgData): {
			[]call Client_fnc_openInteraction;
			false;
		};
		//Holster/Unholster (default key H)
		case ((missionConfigFile >> "RPF_Config" >> "holsterKey") call BIS_fnc_getCfgData): {
			[]call Client_fnc_holster;
			false;
		};
		//Holster/Unholster (default key H)
		case ((missionConfigFile >> "RPF_Config" >> "unlockCarKey") call BIS_fnc_getCfgData): {
			[cursorObject]call Client_fnc_useKey;
			false;
		};
		default {
			false;
		};
	};
}];
```