## Variable 'vars'
To save variables for items that are going to be stored in a vehicle trunk, you need to push them into a variable set to that object called `vars` in format `["varName", varValue]`. For example, the methLab module decides if an object is indeed a methLab by checking if there's a variable called methLab assigned to it. To keep it assigned even after it comes out of the trunk, you need to save the variable this way.

Example:
```
		_arr = _veh getVariable ["vars", []];
		_arr pushBack ["methLab", true];
		_veh setVariable ["vars", _arr, true];
```

## Variable 'action' and trunkWhitelist.hpp

