To save variables for items that are going to be stored in a vehicle trunk, you need to push them into a variable set to that object called `vars` in format `["varName", varValue]`. For example, the methLab module decides if an object is indeed a methLab by checking if there's a variable called methLab assigned to it. To keep it assigned even after it comes out of the trunk, you need to save the variable this way.

Example:
```
		_arr = _veh getVariable ["vars", []];
		_arr pushBack ["methLab", true];
		_veh setVariable ["vars", _arr, true];
```

As of 5.0.0, you can add an executable string that gets formatted so that it will have %1 as the netId of the object that has been taken out of the trunk. This happens by setting a variable called "action" on the object that needs code executed when it's taken out and stored in a vehicle. This variable action is actually an array that works like this [true/false, "executable code when stored", "executable code when taken out"], the first element should be true if there are actions to execute and the second and the third are both strings of executable code.

For example, the fishing module uses this in the following way to add and remove the fishing nets from the server sided array when the objects "stop existing" in the game world:
```
_fishingNet setVariable ["action", [true, "[%1, 1] remoteExecCall ['ServerModules_fnc_manageFishingnet', 2]", "[%1, 0] remoteExecCall ['ServerModules_fnc_manageFishingnet', 2]"]];
```
As said, the %1 gets formatted to the item's netId (https://community.bistudio.com/wiki/netId) so the server can then get it by objectFromNetId (https://community.bistudio.com/wiki/objectFromNetId).
