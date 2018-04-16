## Variable 'vars'
To save variables for items that are going to be stored in a vehicle trunk, you need to push them into a variable set to that object called `vars` in format `["varName", varValue]`. For example, the methLab module decides if an object is indeed a methLab by checking if there's a variable called methLab assigned to it. To keep it assigned even after it comes out of the trunk, you need to save the variable this way.

Example:
```
_arr = _veh getVariable ["vars", []];
_arr pushBack ["methLab", true];
_veh setVariable ["vars", _arr, true];
```

## Variable 'action' and trunkWhitelist.hpp
You can have the trunk system run a function when the item is stored in the trunk and taken from the trunk. This is done by the variable 'action'.

Set the variable on the item with
```
object setVariable ["action", value, true];
```
And remember to add the variable into the 'vars' array as well.
```
_arr = _veh getVariable ["vars", []];
_arr pushBack ["action", value];
object setVariable ["vars", _arr, true];
```
The format for 'action' variable's value is 
```
[isThereAnAction, [[params for the store function], "store function name"],[[params for the take function], "take function name"]]
```
Where the data types are
```
[BOOLEAN, [ARRAY, STRING], [ARRAY, STRING]]
```

An example of this would be how the fishing module uses this system.
```
fishingNet setVariable ["action", [true, [[false],"ClientModules_fnc_manageFishingNet"], [[true],"ClientModules_fnc_manageFishingNet"]]];
```

The function in the first array gets ran when the item is stored in a trunk and the function in the second array when the item is taken from the trunk.

The object itself is appended to the params of the function in both cases and so the passed params to the function become:
```
[theTrunkObject, your, params, here]
```
...So that the first element is the object itself.

### trunkWhitelist.hpp
Each module has a trunkWhitelist.hpp where you must include the function's name that you put into the action variable. This ensures that people can't bypass BattlEye, or overall, run any code they want.

The syntax of this file is also specific since these function names are in an array and they are not the last elements of that array. Hence, you must add a comma at the end of each line (after each function name).

Here are the contents of the Fishing module's trunkWhitelist.hpp
```
"ClientModules_fnc_manageFishingNet",
```