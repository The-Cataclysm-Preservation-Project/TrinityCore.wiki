# Welcome to the TrinityCore 4.3.4.15595 wiki
This page is going to address all common questions to help you to learn about this version of the software.

### Can I play with my patched wow.exe?

No. In order to use this software you need to compile the connection patcher project and use the executable to patch a original wow.exe or wow-64.exe with version 4.3.4.15595. This is because this version of the core uses a different way of communicating with the server than old private servers do.
If you have been able to play with your exe file on other private servers, your exe is not 'clean' and is not compatible for the further steps. You need a clean installation of the client.

### What do I need to patch?

Both Windows and MacOS need a valid WoW.mfil in the World of Warcraft root dir with following content:
```
version=2
server=akamai
    location=http://dist.blizzard.com.edgesuite.net/wow-pod-retail/EU/15050.direct/
manifest_partial=wow-15595-0C3502F50D17376754B9E9CB0109F4C5.mfil
```
Make sure you protect the file from changes by setting write protection (Windows) or locked (MacOS)

#### Windows:
You have to patch the following game components:
* the Wow.exe or Wow-64.exe
* the Battle.net.dll or Battle.net-64.dll (happens automatically)
* the Wow authentication modules which will be downloaded and patched by the connection patcher itself. If the connection patcher should somehow fail to retrieve the auth modules, you can find a backup dump of the modules here:
https://github.com/The-Cataclysm-Preservation-Project/AuthModules

1. You have to download all modules by yourself.
https://github.com/The-Cataclysm-Preservation-Project/AuthModules/tree/master/Windows
The path must be exactly the same "C:/ProgramData/Blizzard Entertainment/Battle.net/Cache/..." as represented in the repository.
2. Get a Clean Wow.exe and a clean Battle.net.dll (4.3.4.15595) and/or Wow-64.exe and Battle-64.net.dll (look at 'I need a full client') !!! DO NOT HAVE THEM IN USERS FOLDER (e.g. C:/Users/braindead/Wow) CHOOSE A PATH LIKE C:/Games/WoW/ !!!
3. Drag Wow.exe and/or Wow-64.exe on connection_patcher
4. Check log if everything worked
5. Rename the existing Wow.exe and Battle.net.dll and/or Wow-64.exe and Battle-64.net.dll 
OR 
move them to another folder
6. Rename the Wow_patched.exe and the Battle.net_patched.dll and/or the Wow-64_patched.exe and Battle-64.net_patched.dll
to: Wow.exe Battle.net.dll Wow-64.exe Battle-64.net.dll
7. If you have a Launcher.exe rename it into something else (e.g. Launcher-Backup.exe)

**_THE EXE AND DLL FILES MUST BE ORIGINAL! You can NOT patch a exe file that has already been patched for private servers._**
If you have been playing on other private server with your WoW.exe, your exe is defitnively NOT original.

#### MacOS:
You have to patch the following game components:
* the 'World of Warcraft-64.app' (in fact the components inside are being patched)
* the Wow authentication modules which will be downloaded and patched by the connection patcher itself. If the connection patcher should somehow fail to retrieve the auth modules, you can find a backup dump of the modules here:
https://github.com/The-Cataclysm-Preservation-Project/AuthModules

1. Get a clean 'World of Warcraft-64.app' (look at 'I need a full client')
2. Open Terminal and drag connection_patcher on it and after that the 'World of Warcraft-64.app' and hit Return/Enter.
3. Check log if everything worked
4. Rename the existing 'World of Warcraft-64.app'
OR 
move them to another folder
5. Rename 'World of Warcraft-64_patched.app' to 'World of Warcraft-64.app'
6. If you have a Launcher.app rename it into something else (e.g. Launcher-Backup.app)
7. Go to '/Users/Shared/Blizzard/Battle.net/Cache/19/c9/' folder and locate the '19C91B68752B7826DF498BF73ACA1103C86962A9A55A0A7033E5AD895F4D927C.auth' file
8. Rightclick and select 'Get Info' and check 'Locked' 

![Screenshot 2022-02-24 at 01 21 42](https://user-images.githubusercontent.com/846960/155433263-ab66580c-143e-43a4-ab69-740f24825fbd.png)
**This is important!**

#### Linux:
Linux is not supported. The new patching method requires the client to have access to the programm data directory which is not emulated by Wine or Proton so unless you can replicate that filesystem 1:1 do not expect the patcher to work on your OS. The auth modules are a crucial component for the login process so skipping them will not work.

**_THE APP MUST BE ORIGINAL! You can NOT patch an app file that has already
 been patched for private servers._**
If you have been playing on other private server with your 'World of Warcraft-64.app', your app is defitnively NOT original.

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