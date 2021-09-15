# Welcome to the TrinityCore 4.3.4.15595 wiki
This page is going to address all common questions to help you to learn about this version of the software.

### Can I play with my patched wow.exe?

No. In order to use this software you need to compile the connection patcher project and use the executable to patch a original wow.exe or wow-64.exe with version 4.3.4.15595. This is because this version of the core uses a different way of communicating with the server than old private servers do.
If you have been able to play with your exe file on other private servers, your exe is not 'clean' and is not compatible for the further steps. You need a clean installation of the client.

### What do I need to patch?

You have to patch the following game components:
* the Wow.exe or Wow-64.exe
* the Battle.net.dll or Battle.net-64.dll
* the Wow authentication modules which will be downloaded and patched by the connection patcher itself. If the connection patcher should somehow fail to retrieve the auth modules, you can find a backup dump of the modules here:
https://github.com/The-Cataclysm-Preservation-Project/AuthModules

1. Get a Clean Wow.exe and a clean Battle.net.dll (4.3.4.15595) and/or Wow-64.exe and Battle-64.net.dll
2. Drag Wow.exe and/or Wow-64.exe on connection_patcher
3. Check log if everything worked
4. Rename the existing Wow.exe and Battle.net.dll and/or Wow-64.exe and Battle-64.net.dll 
OR 
move them to another folder
5. Rename the Wow_patched.exe and the Battle.net_patched.dll and/or the Wow-64_patched.exe and Battle-64.net_patched.dll
to:
Wow.exe
Battle.net.dll
Wow-64.exe
Battle-64.net.dll
6. If you have a Launcher.exe, rename it into something else (e.g. Launcher-Backup.exe)

**_THE EXE AND DLL FILES MUST BE ORIGINAL! You can NOT patch a exe file that has already been patched for private servers._**
If you have been playing on other private server with your WoW.exe, your exe is defitnively NOT original.

### I have patched everything, what now?

Once the patching is complete you should have a Wow-patched.exe or a Wow-64-patched.exe as well as a battle.net-patched.dll or a battle.net-64-patched.dll. If that is the case, delete the original battle.net.dll and replace it with the patched version. Once it's done you are set to go

### I cannot login

If you fail to login it can have multiple reasons:
1. You have to use battlenet accounts. These accounts are different from regular game accounts. They are created via the bnetaccount create command and usual look similar to this: username@mailadress.
2. You screwed up in the previous steps and did not rename the battle.net-patched.dll properly or you fucked up the auth modules. Check that.
3. You are missing the correct .auth files in C:\Program Data\Blizzard Entertainment\Battle.net
4. realmlist.wtf is no longer used. Instead we use the config.wtf file with the SET portal argument.
5. If you get the invalid version login error you have to delete the original wow launcher from your client directory as it's also being checked on login. Since the launcher is deprecated and useless anyways you can safely delete it.
6. Make sure that your ports are all opened for the connections. Battle.net uses port 1119 and the Worldserver uses the ports 8085 and 8086

### The patcher did not patch everything

In order to patch successfully all files must be in the same directly of the connection patcher. Once you start patching the wow.exe file it will patch everything directly after that. So make sure everything is there.

### I need a full client

You may check out our [ClientDownloader](https://github.com/The-Cataclysm-Preservation-Project/ClientDownloader).
It downloads base data like: Wow.exe(Wow-64.exe) and Battle.net.dll(Battle.net-64.dll) from blizzard servers (as long they are available).
To get the rest data you may use [WowRegeneration](https://github.com/The-Cataclysm-Preservation-Project/wowregeneration).
Because of legal reasons there will be no torrent or hosting of a full client. Use the provided tools to retrieve the original data from Retail servers.