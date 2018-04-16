1. Download all the files from github or a mirror if available
2. Read documents called **LICENSE.txt**, **extDB3-License.txt** and **extDB3-License-FLOSS-Exception.txt**
3. Setting up the database
	1. Navigate to folder **SQL**, take out **rpframework.sql** and import it into a MySQL database. You can use programs like MAMP to host a MySQL server.
	2. **IMPORTANT!!** If you choose an another name for your database than rpframework, **you need to modify rpf_server\External\ExtDB\fn_DBSetup.sqf**. You need to change "rpframework" to "yourDB" on line 19.
	3. Install Visual Studio C++ Redistributable 2015 32bit + 64bit version https://www.microsoft.com/en-us/download/details.aspx?id=48145 (Required for ExtDB3)
    4. If you have problems with the database, try using the root user, but in the long run, it isn't the best idea ever.
4. Setting up the mission and server files for RPFramework and ExtDB3
	1. Drag and drop everything form the **bin** folder into your Arma 3 folder (Or the folder in which you have all your mods and the MPMissions folder)
    2. The included ExtDB3 version will be outdated and you can get the most recent one from https://bitbucket.org/torndeco/extdb3/downloads/
5. Distribute @RPFramework or the addons inside it to your players
6. Testing RPFramework
    1. Enable @RPFramework, @RPF_Server and @ExtDB3 on your server. If you're using TADST, your parameters should look like this ` -port=2302 "-config=armaLocation\Arma 3\TADST\rpf\TADST_config.cfg" "-cfg=armaLocation\Arma 3\TADST\rpf\TADST_basic.cfg" "-profiles=armaLocation\Arma 3\TADST\rpf" -name=rpf -pid=pid.log -ranking=ranking.log "-mod=@extDB3;@RPF_Server;@RPFramework"`
	2. You should use the arma3server_x64.exe to run the server
    3. Enable @RPFramework in Arma 3 mods, start up the server and try joining it
    4. If something is wrong, head over to our [discord server](https://discord.gg/JvRRuTm) and ask for support
7. **ADDITIONAL INFO: Modifying RPFramework and porting it to another map:**
	1. Change mission's map suffix to .yourMap
	2. Go through RPF_Server/Functions/modules and look at each module's config file and change the locations of the markers and shops for example to match the new map. **If you're using ShopSystem/Mining/Delivery modules, remember to change the shop and marker locations in their config on the server side!** You can also do general configuration in RPFramework server & mission config files.
8. You can localize marker names etc. in @RPF_Server\addons\rpf_server\stringtable.xml