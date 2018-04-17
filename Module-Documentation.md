### General
Modules are additional script packages that can depend on the core of RPFramework, but the core never depends on a module. Modules can overwrite settings, add functions, dialogs, sounds and much more. Modules can be distributed under different licenses than the core of RPFramework.
The core is a bunch of basic functionality that creates a fairly limited game experience and loads in modules.

RPFramework has some modules by default, that have been made solely for the purpose of showing module creators how their modules can change the framework. These default modules also make the mission somewhat playable.

### Creating a module
Modules add features to RPFramework. If you are a scripter, you already know how to make modules because they are just bunch of functions, dialogs and sounds for the mission and server. They aren't anything special, but they just make things a bit more modular and easier for the user of the framework.

You can add any functions, sounds, dialogs, titles and database functionalty. It is also very important that you follow the correct module structure and init function name.

When finally releasing your module, please include a readme with proper installing instructions that every user can understand. If you want to release your module under the same license as RPFramework your module can be included in the following RPFramework releases and you will be consired a contributor to the team.

Module structure on mission's side
```
| modules
|_ YourModule
|__ fn_initYourModule.sqf
|__ fn_function1YourModule.sqf
|__ fn_function2YourModule.sqf
|__ config.hpp
|__ Functions.hpp
|__ Dialogs.hpp
|__ RemoteFunctions.hpp
|__ RscTitles.hpp
|__ Sounds.hpp
|__ trunkWhitelist.hpp
|__ usableWhitelist.hpp
```
You should include all of these .hpp files in your module so that the user doesn't need to check if your module needs to be included into moduleSounds.hpp and so on.

It does create a clutter of files for every module, but this allows for very easy adding of new modules.

Module structure example on server's side
```
| modules
|_ YourModule
|__ fn_initYourModule.sqf
|__ fn_serversideFunction1YourModule.sqf
|__ config.hpp
|__ Functions.hpp
```

You can check out the example module or any other module included with RPFramework for more information on structuring

You can also add actions to the interaction menu in any of your scripts, but it should be done in your init file or by calling another function initializing menu actions first in your init.

#### Interaction menu

**Interaction menu actions need to be added within 5 seconds of server initialization on the server side!**
This is because after the 5 seconds, interaction items array gets compileFinaled and publicVariabled to all clients so that nobody can manipulate the interaction items and run their own code with it.

Interaction menu used is RPFramework's internal interaction system. Adding interaction menu items happens by adding an array in correct format to the master array of RPFramework's interaction system.

Since the interaction menu uses categories for fitting more actions inside of it, there is a special way to add actions to a category or making your own new category.

To make a new category and add a new interaction item there you can check the BasicMedical module for an example, since it adds the "Medical" category into the interaction system.
Here's an example:
```javascript
RPF_InteractionMenuItems pushBack [
	'Category name',
	"['Category name'] call Client_fnc_interactionSub"
];
```
The category name can be localized or not. The format of this array is in short:
```
INDEX - DESCRIPTION - DATA TYPE
0 - Category name - STRING
1 - Action that gets called when user presses the category button, you should keep this as it is and just change the category name to be identical - STRING
```

Then you want to add the "sub-actions" into your category.

The first element of this array is your category name and should be identical to the previous ones.
The second element is an array of interaction action arrays that get put into the interaction menu. This is where the magic happens - kind of.

The format of these actions is as follows:
```
0 - Array of conditions that all need to be true for the action to show up - ARRAY
1 - Array where
	0 - Text on the action button - STRING
	1 - Code that gets called when button is pressed - STRING
```

An example would be as follows:
```javascript
_menuItems = [
	'Category name',
	[
		[
			["condition1", "condition2"],
			["Button text", "code action"]
		],
		[
			[" vehicle player in RPF_PoliceVehicles ", "player getVariable 'cop' > 0"],
			["Police DB", "[]call ClientModules_fnc_policeComputer"]
		],
		[
			["cursorObject isKindOf 'Man'", "!alive cursorObject"],
			["Try to wake up the dead guy", "hint 'Good try, but you can not wake up the dead'"]
		]
	]
];

RPF_InteractionSubItems pushBack _menuItems;
```

If you wish to use an existing category, the available ones are:
* STR_RPF_CORE_INTERACTION_CAT_OTHER
* STR_RPF_CORE_INTERACTION_CAT_PLAYER
* STR_RPF_CORE_INTERACTION_CAT_VEHICLES
* STR_RPF_CORE_INTERACTION_CAT_INTERACTION

And there is a special function for adding actions into these categories.
Here's an example:
```javascript
_menuItems = [
	[
		["alive player"],
		["Show a hint", "hint 'hello'"]
	]
];

["STR_RPF_CORE_INTERACTION_CAT_OTHER", _menuItems]call Server_fnc_addSubInteractions;
```


**Adding food and drink items:**

You can add drinkables and edibles to RPFramework's "Use Item" system by adding them to the correct global arrays in the correct format.
Example:
```javascript
_edible = [
	["RPF_Items_Olives", 20],
	[classname, amount_of_hunger_removed]
];
{
	RPF_Edibles pushBack _x;
}forEach _edible;
_drinkable = [
	["RPF_Items_Canteen", 90],
	[classname, amount_of_thirst_removed]
];
{
	RPF_Drinkables pushBack _x;
}forEach _drinkable;
```

#### Adding usable items:

Adding usable items happens by adding the item to RPF_Usables array just like you have done with the interaction actions, drinkables and edibles.

Format is `["The item's classname", [params for the function ran due to consuming the item], "The function ran"]`
See below for examples.

Remember to add all functions that are going to be ran to your module's `usableWhitelist.hpp` in format:
```javascript
"Function name",
```

For example the Farming module's `usableWhitelist.hpp` looks like this:
```javascript
"ClientModules_fnc_plantPlantae",
```

This whitelisting makes sure that nobody can run any code or functions they wish. It is important to add a comma after each entry since these files are included in an array where they aren't the last elements.

You can also add the whitelisted functions straight into the whitelist array in the mission config.

Example:
```javascript
_usable = [
	["RPF_Items_Olives", ["RPF_Items_Olives"], "Client_fnc_eatItem"],
	["RPF_Items_Canteen", ["RPF_Items_Canteen"], "Client_fnc_drinkItem"],
	[classname, function params, function name]
];
{
	RPF_Edibles pushBack _x;
}forEach _usable;
```

Now important step is making sure to include all your functions in the Functions.hpp which will end up in CfgFunctions.

**Proper way of doing the CfgFunctions class:**

Basically, your classes correspond to the filenames in your module's folder without the fn_ part and .sqf ending. For the CfgFunctions part in the mission, you will have a different path than the server to your module folder so make sure you notice this when you write the file line of your class.
RPFramework's system has a moduleFunctions.hpp inside mission/server > Functions > modules > CONFIG where the user of RPFramework will include your module's own Functions.hpp. So when you are making a module, you have to put all your functions into your module's folder in a file called Functions.hpp. By using this kind of structure and strict naming, we hope to make it easier for the user to add modules to RPFramework.

This would go to mission > Functions > modules > YourModule > Functions.hpp
```C++
class YourModule {
  file = "Functions\modules\YourModule";
  class initYourModule {};
  class function1YourModule {};
  class function2YourModule {};
};
```

This one would go to RPF_server > server > modules > YourModule > Functions.hpp
```C++
class YourModule {
  file = "RPF_server\server\modules\YourModule";
  class initYourModule {};
  class serversideFunction1YourModule {};
};
```

You can add sounds, dialogs and titles in your Sounds.hpp, Dialogs.hpp and RscTitles.hpp. You can head over to BI wiki to find out more about how these configs work. Sounds and RscTitles will be included inside CfgSounds and RscTitles but Dialogs.hpp will be included straight in to description.ext so this allows you to define other things in to description.ext inside Dialogs.hpp.

**Database:**

RPFramework uses ExtDB3 and its SQL_CUSTOM protocol to interact with a MySQL database. You can read about this extension and protocol over at https://bitbucket.org/torndeco/extdb3/wiki/browse/ and include the prepared statements that your module needs with your package.
Here is an example of a prepared statement you could include with your module. You should use `[_query, _mode] call ExternalS_fnc_ExtDBasync;` for database calls, but RPFramework does indeed offer an alternative which does the same thing as ExternalS_fnc_ExtDBasync, it's called with `[_mode, _query] call ExternalS_fnc_ExtDBquery;`.
Source: https://bitbucket.org/torndeco/extdb3/wiki/extDB3%20-%20sql_custom.ini
```
[getPlayerSave]
;; Prepared Statement = true
;;   If set to false, uses SQL instead of Prepared Statement
;; Return InsertID = false

;; Strip Chars = ""
;; Strip Chars Mode = 0
;;    Incase you want to override the Strip Chars from [Default]

SQL1_1 = SELECT * FROM PlayerSave WHERE PlayerUID = ? AND MapID = ?;
SQL1_INPUTS = 1,2
```

**RemoteExec**

If your module is using remoteExec, remember to add the functions it needs to the RemoteFunctions.hpp located in every module's main folder.
Example:
```
        /* Client functions */
        Function(Client_fnc_loadInventory,CLIENT)
        /* Server functions */
        Function(Server_fnc_initStats,SERVER)
```
For more info: https://community.bistudio.com/wiki/CfgRemoteExec and https://community.bistudio.com/wiki/Arma_3_Remote_Execution

**Money**

Money is being handled completely by the server and when modified, it will be updated instantly to the database.

To make everyone's life easier, there are helper functions for adding and removing money from player's bank and cash balance in `RPFramework\RPFramework.Altis\Functions\core\Money`

These helper functions are:
```
	Client_fnc_addBank
	Client_fnc_addCash
	Client_fnc_removeBank
	Client_fnc_removeCash
```
Each one of them only takes one argument and that is the amount of money being added or removed.