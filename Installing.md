## Installing RPFramework
1. Download all the files from github or a mirror if available
2. Read documents called **LICENSE.txt** and **COPYING.txt**
3. Setting up the database
	1. Navigate to folder **External Files**, take out **rpframework.sql** and import it into a MySQL database
	2. Download extDB2 http://www.armaholic.com/page.php?id=26096 and set it up on your server
	3. Replace **extdb-conf.ini** in **@ExtDB2** with the same file provided in folder **External Files** and find line **74** where you should change the mysql details to correspond to your database's.
	4. Drag and drop the **extDB** folder from **External Files** to **@ExtDB2** and choose to replace everything
4. Setting up the mission and server files for RPFramework
	1. Navigate to folder **bin** and move **@RPF_Server** and **@RPFramework** to your server's main Arma 3 Folder
	2. Move **RPFramework.Altis** to your server's MPMissions folder
5. Distribute @RPFramework or the addons inside it to your players
6. **ADDITIONAL INFO: Modifying RPFramework and porting it to another map:**
	1. Change mission's map suffix to .yourMap
	2. Navigate to **RPFramework.yourMap\Functions\core\Init** and open up **fn_miscVariables.sqf**. Here you can change item classes, usable items, vehicle classes, keybinds and physical items that you can pick up.
	3. Glance through every module's init scripts in **RPF_Server\server\modules** and **RPFramework.yourMap\Functions\modules** and change everything that is needed.
	4. Note for people using a default module called **ShopSystem**: Please edit shop positions to correspond to places on your new map in **RPF_Server\server\modules\fn_initShops.sqf**!!
