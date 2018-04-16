* Visit our [website](https://rpframework.github.io/) to get more modules or submit your own!

1. **These are general guidelines, you should read the readme provided by the module you are installing**
2. Download all files for the module you are installing and **read the module's readme and license!!**
3. Setting up the database
	1. Refer to the module's readme
4. Setting up addons
	1. Module should have provided a **@RPFramework\Addons** folder where you have addons that you need to distribute to your players **if there are any**
5. Navigate to **RPFramework.yourMap\Functions\modules** and place the module's folder there
6. Navigate to **RPFramework.yourMap\Functions\modules\CONFIG** and open up **moduleInit.hpp**, **moduleDialogs.hpp**, **moduleFunctions.hpp**, **moduleRscTitles.hpp**, **moduleConfigs.hpp**, **moduleSounds.hpp**, **moduleTrunkWhitelist.hpp** and **moduleUsableWhitelist.hpp**.
7. In **moduleInit.hpp** add an element to array called **RPF_initModules** in format `"ClientModules_fnc_initMODULE"`, remember that the last array element doesn't need a comma after it but every element before it does
8. In **moduleDialogs.hpp**, **moduleFunctions.hpp**, **moduleRscTitles.hpp**, **moduleConfigs.hpp**, **moduleSounds.hpp**, **moduleTrunkWhitelist.hpp** and **moduleUsableWhitelist.hpp** add a new line in format `#include "..\MODULE\CURRENTFILESUFFIX.hpp"` where **CURRENTFILESUFFIX** is the "suffix" of the current file. For **moduleFunctions.hpp** the **CURRENTFILESUFFIX** would be **Functions**.
9. Navigate to **@RPF_Server\addons\rpf_server\Functions\modules\CONFIG** and open up **moduleInit.hpp**, **moduleFunctions.hpp** and **moduleConfigs.hpp**
10. In **moduleInit.hpp** add an element to array called **RPF_initModules** in format `"ServerModules_fnc_initMODULE"`, remember that the last array element doesn't need a comma after it but every element before it does
11. In **moduleFunctions.hpp** and **moduleConfigs.hpp** add a new line in format `#include "..\MODULE\CURRENTFILESUFFIX.hpp"` where **CURRENTFILESUFFIX** is the "suffix" of the current file. For **moduleFunctions.hpp** the **CURRENTFILESUFFIX** would be **Functions**.