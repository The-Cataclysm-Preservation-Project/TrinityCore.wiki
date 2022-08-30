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

### I need a full client

#### Windows:
You may check out our [ClientDownloader](https://github.com/The-Cataclysm-Preservation-Project/ClientDownloader).
It downloads base data like: Wow.exe(Wow-64.exe) and Battle.net.dll(Battle.net-64.dll) from blizzard servers (as long they are available).

To get the rest data you may use [WowRegeneration](https://github.com/The-Cataclysm-Preservation-Project/wowregeneration).
Because of legal reasons there will be no torrent or hosting of a full client. Use the provided tools to retrieve the original data from Retail servers.
To get the rest data you may use [WowRegeneration](https://github.com/The-Cataclysm-Preservation-Project/wowregeneration).
Because of legal reasons there will be no torrent or hosting of a full client. Use the provided tools to retrieve the original data from Retail servers.

#### Mac:

Note: Since macOS Catalina 32bit software won't work anymore.
You have to download the 64bit app from: http://us.media.battle.net.edgesuite.net/downloads/wow-installers/live/WoWLive-64-Mac-15595.zip

The 32bit client can't be patched (yet). Please use the 64bit client.
Create a .sh file, add the code below and execute it via the terminal by `sh example.sh`
```
#!/bin/sh

curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/8/984F6AFAB3CF3331489E686DB7D7CCCD --create-dirs -o 'Background Downloader.app/Contents/Info.plist'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/E/F/EFADD8EFBA8164F098226FFEAFA4A55D --create-dirs -o 'Background Downloader.app/Contents/MacOS/Blizzard Downloader'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/5/C51061101B80074641C4904C7D4AE0F0 --create-dirs -o 'Background Downloader.app/Contents/PkgInfo'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/1/3107E3A5686F49E566E883487FCCB4AC --create-dirs -o 'Background Downloader.app/Contents/Resources/btn_warning_off.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/E/6EC704272A3D30D38EE04502CDB9BB84 --create-dirs -o 'Background Downloader.app/Contents/Resources/bullet.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/3/737BDF49155F3EFFDC60F2EAB0F16243 --create-dirs -o 'Background Downloader.app/Contents/Resources/checked.tiff'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/F/3FC7E56F38D960D51EA17C9D8CAB8EBF --create-dirs -o 'Background Downloader.app/Contents/Resources/downloader-grey.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/B/CBD59CA54E1A52FD6A8627E4BFCFECAF --create-dirs -o 'Background Downloader.app/Contents/Resources/downloader-splash-zhCN.jpg'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/0/20D7FE9D5C0A5AC8AD617744AB360E5B --create-dirs -o 'Background Downloader.app/Contents/Resources/downloader-splash-zhTW.jpg'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/1/B11CD86C57A7EEEB4937FDEBD7AA8199 --create-dirs -o 'Background Downloader.app/Contents/Resources/downloader-splash.jpg'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/E/1EFC248B744DF804C3851A4CF2D7C534 --create-dirs -o 'Background Downloader.app/Contents/Resources/Downloader-ui.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/3/833655CA41E58652FE6EA29E69AEDF98 --create-dirs -o 'Background Downloader.app/Contents/Resources/downloader.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/3/B32A0875D8AB0ABFAA0D19D674C09CE3 --create-dirs -o 'Background Downloader.app/Contents/Resources/green.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/5/4/5485BA7BCFDB0365E14309BA78526112 --create-dirs -o 'Background Downloader.app/Contents/Resources/listfile'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/5/B5CC0F53FC192CDB8D13DA4B8B6D83E6 --create-dirs -o 'Background Downloader.app/Contents/Resources/red.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/F/1FB2564A5E13F918D903AB23E63E7A46 --create-dirs -o 'Background Downloader.app/Contents/Resources/signature'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/F/7/F74C24626BD3278C64B8C2170259CC24 --create-dirs -o 'Background Downloader.app/Contents/Resources/SkinDownloader.mpq'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/2/92AA5BBD07867A1ABBD9EC7A81FAE8A9 --create-dirs -o 'Background Downloader.app/Contents/Resources/star4.tiff'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/E/AED54465D46D5C8130965BC1C07D6454 --create-dirs -o 'Background Downloader.app/Contents/Resources/yellow.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/E/2E41F9DC006037AB1A2EB4E0143D4FEC --create-dirs -o 'Blizzard Updater.app/Contents/Info.plist'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/7/878518272C7E8BA5CA18EA25411C3015 --create-dirs -o 'Blizzard Updater.app/Contents/MacOS/Installer'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/8/D8DC24A9E1F7E280B7CFCFAD0ACE322D --create-dirs -o 'Blizzard Updater.app/Contents/PkgInfo'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/7/271E029DD69C6FB5DF666809562FCBF2 --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Alert.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/4/3/434C4C9DB274C1DD569FEFE1F148D62E --create-dirs -o 'Blizzard Updater.app/Contents/Resources/CD.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/1/B1810FA663610CB274F734932DCD103A --create-dirs -o 'Blizzard Updater.app/Contents/Resources/en_GB.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/9/299F03620DFC20C4B21152252E20B326 --create-dirs -o 'Blizzard Updater.app/Contents/Resources/English.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/F/DF6999F13F1C388E9D7D9A8D0F2BE586 --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Error.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/B/2BEE6B8336C963CEDF1917D5AAD9501E --create-dirs -o 'Blizzard Updater.app/Contents/Resources/French.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/F/3F4A97E49C7FE9E22041B4AE4222D09F --create-dirs -o 'Blizzard Updater.app/Contents/Resources/German.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/2/620633D597881B745354A379EA18D3ED --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Icon.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/0/90D1E34BF630BC307935C624344C4A9B --create-dirs -o 'Blizzard Updater.app/Contents/Resources/InstallerMainWindow-ui.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/E/0E0BD2838272B24A156FB3AE2A4842A1 --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Italian.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/C/7C49DFDA1C04DAA4760D005BC213FFFC --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Japanese.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/E/F/EF863E14DFFC123AE7207EDD9AB890AB --create-dirs -o 'Blizzard Updater.app/Contents/Resources/ko.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/0/D0AA5E8BC207CCEF327B2A25771BF10E --create-dirs -o 'Blizzard Updater.app/Contents/Resources/listfile'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/1/11B59EFC2F7FF15F6C4F917BAADEBA5A --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Message.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/0/6029B405D9C88307F8AC29892E5B0935 --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Polish.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/C/AC4201AB1737257695206B7B07BB593E --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Portugese.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/F/C/FCAC9012127B93D50A0646EF0F067D4F --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Russian.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/D/3D4C5773BCFFE03F965743EE1337DF7A --create-dirs -o 'Blizzard Updater.app/Contents/Resources/signature'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/9/B96FA52208DB6498A4A7BDD758B40F71 --create-dirs -o 'Blizzard Updater.app/Contents/Resources/SkinUpdater.mpq'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/9/893ED90962F925DEC018151F78C2CB5B --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Spanish.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/7/2791C4410CDB57D9A1B0D25DDEB51503 --create-dirs -o 'Blizzard Updater.app/Contents/Resources/Warning.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/3/A32CDA57FEAC085B6BA8EC4554737F7F --create-dirs -o 'Blizzard Updater.app/Contents/Resources/zh_CN.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/9/696020FCA580BADD9C29FD3F701DD45E --create-dirs -o 'Blizzard Updater.app/Contents/Resources/zh_TW.lproj/Localizable.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/0/C0A9A901C72D2742627C28AAC7635DC1 --create-dirs -o 'World of Warcraft Launcher.app/Contents/Info.plist'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/0/D0E0CA1441023EAC58685C10A728372E --create-dirs -o 'World of Warcraft Launcher.app/Contents/MacOS/Launcher'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/4/B499576D2301E525319FCC3733798C95 --create-dirs -o 'World of Warcraft Launcher.app/Contents/PkgInfo'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/2/32A627B390706FC77E0099A415DA697F --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/BlizzardComponent.xml'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/9/B9628DC6AD0991AB15F2773734C94FCB --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/btn_warning_new.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/1/3107E3A5686F49E566E883487FCCB4AC --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/btn_warning_off.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/E/6EC704272A3D30D38EE04502CDB9BB84 --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/bullet.png'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/E/BE7627CEB3DAC78C214EE46273E4788D --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/listfile'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/6/8642060E5DB1829D5E0D7FE611DBDFC8 --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/MainMenu-ui.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/1/31AC59F79ABE500CDB70701273AD431C --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/signature'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/6/2632D2A766CABAE6BFC82EBD24A4B322 --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/SkinLauncher.mpq'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/5/4/5444E69FDEDC790F44D2795B3F9AD834 --create-dirs -o 'World of Warcraft Launcher.app/Contents/Resources/wow.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/E/9EBDFA9A2A2A6A4C87455D02798A7170 --create-dirs -o 'World of Warcraft Repair.app/Contents/Info.plist'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/E/7EC568AFA4028223F07B8CEFDBD5F65A --create-dirs -o 'World of Warcraft Repair.app/Contents/MacOS/RepairWoW'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/B/8B71E4FF95488C6CCE8660BBBCB2A94B --create-dirs -o 'World of Warcraft Repair.app/Contents/PkgInfo'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/2/827E08572811DC8A0D9A128BE08659A8 --create-dirs -o 'World of Warcraft Repair.app/Contents/Resources/Repair WoW.skin.mpq'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/F/BF498C05AF7B9E56976AD5162DE0D31D --create-dirs -o 'World of Warcraft Repair.app/Contents/Resources/RepairWoW-grey.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/F/0FAF7DB77872D5AD1E9E6B242C443829 --create-dirs -o 'World of Warcraft Repair.app/Contents/Resources/RepairWoW-ui.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/D/1D524E71DA67A3C3C1F3DB88E4B7CF37 --create-dirs -o 'World of Warcraft Repair.app/Contents/Resources/RepairWoW.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/A/1A6B1BFDADB2AD61C69D12D333E1D3A9 --create-dirs -o 'World of Warcraft.app/Contents/_CodeSignature/CodeResources'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/9/D93915678FB2F9071EAB0C2BECFB8F3C --create-dirs -o 'World of Warcraft.app/Contents/Frameworks/Battle.net.bundle'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/5/7/57E72CAE12091DAFA29A8E4DB8B4F1D1 --create-dirs -o 'World of Warcraft.app/Contents/Frameworks/DivxDecoder.dll'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/6/86E711018CDA73FF46CC974BCE093CFD --create-dirs -o 'World of Warcraft.app/Contents/Helpers/ClampCursorProcess'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/4/A4A726BED567930F18D4ACBDC49F9691 --create-dirs -o 'World of Warcraft.app/Contents/Helpers/MovieProxy'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/1/8157E667961663B99F756E71CA252115 --create-dirs -o 'World of Warcraft.app/Contents/Info.plist'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/4/942F434F2DA808AED96F4207FD7738FB --create-dirs -o 'World of Warcraft.app/Contents/MacOS/World of Warcraft'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/6/D61AD07E3E6043F59D833A233F16A7A8 --create-dirs -o 'World of Warcraft.app/Contents/PkgInfo'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/1/C1702F0BEDD8706EC469F02B895C7A68 --create-dirs -o 'World of Warcraft.app/Contents/Resources/BlizzardComponent.xml'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/F/BF97D4B63DB85A302220B4CCABAACD31 --create-dirs -o 'World of Warcraft.app/Contents/Resources/English.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/9/699FE11D861A87F2B696A7BFCB7EA3A0 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/_CodeSignature/CodeResources'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/0/301963388720FAADF1831D3941B1A499 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/Info.plist'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/3/636AA3EE7B8BE40F5BDF3D0EDC23C24B --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/MacOS/Error Reporter'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/3/23B7D7D024ABB0F558420E098800BF27 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/PkgInfo'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/B/1BAFE4800F577C5933F76C84D74D7765 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/Resources/English.lproj/MainMenu.nib/classes.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/5/05D2F12F21849C2D7ABA60C52112BC74 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/Resources/English.lproj/MainMenu.nib/info.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/9/7981BE914B79AC10C96131E736F6FAC7 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/Resources/English.lproj/MainMenu.nib/keyedobjects.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/4/24A16377A8E831052FE95083428CF0B3 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Error Reporter.app/Contents/Resources/wow-error.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/0/20AB528964B97A58F8D243A2D4E5A7D3 --create-dirs -o 'World of Warcraft.app/Contents/Resources/es-419.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/0/20AB528964B97A58F8D243A2D4E5A7D3 --create-dirs -o 'World of Warcraft.app/Contents/Resources/es.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/7/D71433B62AC2D0A9226FA634FB04EAFA --create-dirs -o 'World of Warcraft.app/Contents/Resources/French.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/5/859AC87AD47490D276532E9DB40E850E --create-dirs -o 'World of Warcraft.app/Contents/Resources/German.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/5/2/521CF96FF95CBCAE207D0CE073A3A889 --create-dirs -o 'World of Warcraft.app/Contents/Resources/ko.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/F/2F1B2B5CD12C21A001010397CF51243A --create-dirs -o 'World of Warcraft.app/Contents/Resources/Main.nib/classes.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/2/6278FF368F9DBFB25691F446FDA6A401 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Main.nib/info.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/C/1CD62D13508C82E7014CE631031E1943 --create-dirs -o 'World of Warcraft.app/Contents/Resources/Main.nib/objects.xib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/5/95140647AA535CC3C6A5B5150FCD2795 --create-dirs -o 'World of Warcraft.app/Contents/Resources/MainMenu.nib/designable.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/5/8590011AF9745CD8AB2B01E89631893A --create-dirs -o 'World of Warcraft.app/Contents/Resources/MainMenu.nib/keyedobjects.nib'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/2/32FEB28B780577E86BDA4564779CC0EA --create-dirs -o 'World of Warcraft.app/Contents/Resources/mpq.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/B/6B650DFA783E10DD6743C72002FADF01 --create-dirs -o 'World of Warcraft.app/Contents/Resources/pt-BR.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/3/63D5F8A68EEB56674ACFAD459064917F --create-dirs -o 'World of Warcraft.app/Contents/Resources/ru.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/5/4/5444E69FDEDC790F44D2795B3F9AD834 --create-dirs -o 'World of Warcraft.app/Contents/Resources/wow.icns'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/2/B2953B24EF8372FB75069D39F741BBC9 --create-dirs -o 'World of Warcraft.app/Contents/Resources/zh-Hans.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/5/65D64B766431F0F91F6703AD26E40439 --create-dirs -o 'World of Warcraft.app/Contents/Resources/zh-Hant.lproj/Startup.strings'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/B/3BD7B1181B4179206503839263D7C532 --create-dirs -o 'Data/deDE/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/4/1/41971F1E990EFACEB2FEE40A04457FEC --create-dirs -o 'Data/deDE/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/8/080AA30D9C841F653DE6912320C50D54 --create-dirs -o 'Data/deDE/Documentation/Manual.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/E/DE9A89E001EB161A915DF635A33BBFDF --create-dirs -o 'Data/deDE/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/E/6/E68F4B70DD7EAE002A767277962996A8 --create-dirs -o 'Data/deDE/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/2/2284E1840952F27AC226333AE69995A4 --create-dirs -o 'Data/deDE/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/F/2/F220A82F3B7EB722A5F4C09BF0CD4A28 --create-dirs -o 'Data/deDE/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/E/0E7E8EFDAE4849795DF09E2CD0B9A8E4 --create-dirs -o 'Data/enGB/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/A/7A46609E583E5341EFA75EBD7BAABE94 --create-dirs -o 'Data/enGB/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/F/D/FD1B06616F866C00FDA41AEE809BCBC5 --create-dirs -o 'Data/enGB/Documentation/Manual.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/E/E/EE202130160AD4C0C3EF9E91EBDC331C --create-dirs -o 'Data/enGB/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/D/7D39250CA240AD049FD23E59A8E46F9D --create-dirs -o 'Data/enGB/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/7/379005C880B2FC41DB7D1D722D7E47FC --create-dirs -o 'Data/enGB/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/E/0E7E8EFDAE4849795DF09E2CD0B9A8E4 --create-dirs -o 'Data/enGB/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/1/01ABBFCF222EAFDCF35F12DDC44D1302 --create-dirs -o 'Data/enTW/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/7/A794F34A109046DB0086F20F21774217 --create-dirs -o 'Data/enTW/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/5/D/5D98D735044878246BEF65A4EC5845FF --create-dirs -o 'Data/enTW/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/9/29301EF0902F898C3C6B9A19A088F2A8 --create-dirs -o 'Data/enTW/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/5/65CDA211F318236A9320D3521052E964 --create-dirs -o 'Data/enTW/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/1/01ABBFCF222EAFDCF35F12DDC44D1302 --create-dirs -o 'Data/enTW/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/8/A80EDE4E7EAA1B0E209102588E228A34 --create-dirs -o 'Data/ruRU/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/C/0C2027752B258809423EF0E2601F9557 --create-dirs -o 'Data/ruRU/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/0/604C9A4A32315F9D2DAF68BD613FD970 --create-dirs -o 'Data/ruRU/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/2/320DAEE30EF4476633E6D2F5D8B83BBA --create-dirs -o 'Data/ruRU/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/1/1/11D147ABE71BE5D285841D82301365E0 --create-dirs -o 'Data/ruRU/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/3/A32868D7390C20885A700F8A2548B836 --create-dirs -o 'Data/ptPT/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/A/7A28CB2035CFC32EC60725C403B5706F --create-dirs -o 'Data/ptPT/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/2/C25D7AA2709F6AB63E1F85FE8906AFE9 --create-dirs -o 'Data/ptPT/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/1/01ABBFCF222EAFDCF35F12DDC44D1302 --create-dirs -o 'Data/zhTW/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/7/A794F34A109046DB0086F20F21774217 --create-dirs -o 'Data/zhTW/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/5/D/5D98D735044878246BEF65A4EC5845FF --create-dirs -o 'Data/zhTW/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/9/29301EF0902F898C3C6B9A19A088F2A8 --create-dirs -o 'Data/zhTW/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/5/65CDA211F318236A9320D3521052E964 --create-dirs -o 'Data/zhTW/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/0/1/01ABBFCF222EAFDCF35F12DDC44D1302 --create-dirs -o 'Data/zhTW/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/D/2D5FCBDC79EF7AB28EFFA382C855B379 --create-dirs -o 'Data/ptBR/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/8/C8FD6E5BD0DCE60EF63CF0A03F4235A2 --create-dirs -o 'Data/ptBR/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/3/93801B6A68034E514D30138BA0783C02 --create-dirs -o 'Data/ptBR/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/9/699DA5D69C41F9B6338BE54CF3E1891D --create-dirs -o 'Data/frFR/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/4/2443A704D185FF23B0C9160CFC383631 --create-dirs -o 'Data/frFR/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/5/D5BBBD3AA518D92B285AA42D2EF5560E --create-dirs -o 'Data/frFR/Documentation/Manual.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/2/92F2BCA6E5CDD05DC9042EB816C8E1CC --create-dirs -o 'Data/frFR/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/2/92DBAE57BF57F6A3EA385B30CAC72195 --create-dirs -o 'Data/frFR/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/4/F/4FCA53E307F1EEA220CDAA4EE29BC0AF --create-dirs -o 'Data/frFR/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/9/699DA5D69C41F9B6338BE54CF3E1891D --create-dirs -o 'Data/frFR/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/C/DCDDA2188FA936D7C604832A452854F3 --create-dirs -o 'Data/esES/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/7/87DEC52C902612C301F6F204ED29F2D3 --create-dirs -o 'Data/esES/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/C/CC727EFA7707A559FD0BF14A37C5D769 --create-dirs -o 'Data/esES/Documentation/Manual.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/E/1/E16FCB08E796F92EB81C6E9124DA5BD3 --create-dirs -o 'Data/esES/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/6/265758187DBAF9BFE5397EF14B83C4DF --create-dirs -o 'Data/esES/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/1/C1AF427143BEE2F33308D1756A5569C9 --create-dirs -o 'Data/esES/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/5/2531CA5EEC680C2DF61BF9453239C955 --create-dirs -o 'Data/esES/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/8/C8BB9146D0AD2E3DA02994D048D4A8BB --create-dirs -o 'Data/esMX/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/7/87DEC52C902612C301F6F204ED29F2D3 --create-dirs -o 'Data/esMX/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/8/6852FCCFB24227B846A5CE7F7A76E269 --create-dirs -o 'Data/esMX/Documentation/Manual.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/F/DF15F7BF11149250F0B7DC9173F32B93 --create-dirs -o 'Data/esMX/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/D/8D7AADBCD6D59B55C83118CA2237D876 --create-dirs -o 'Data/esMX/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/C/E/CE44C5F394606598E930D881FCF3E47F --create-dirs -o 'Data/esMX/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/B/2BA127759AE39E8B40212D195282DB8D --create-dirs -o 'Data/esMX/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/E/8EAF38EB3F7229D518C94E47A77D7302 --create-dirs -o 'Data/koKR/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/4/1/41971F1E990EFACEB2FEE40A04457FEC --create-dirs -o 'Data/koKR/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/D/6/D6B3E167940E20393E610CB9518338CD --create-dirs -o 'Data/koKR/Documentation/Manual.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/0/90F8E88342792EA66BE9CB2448823902 --create-dirs -o 'Data/koKR/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/A/7/A7734301D6DD34C811822C60F0146A11 --create-dirs -o 'Data/koKR/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/3/9/39B96255FB8C9417E566D6A6D084887C --create-dirs -o 'Data/koKR/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/8/F/8F34D5DBCAA922D6A5DEB632F9522C0A --create-dirs -o 'Data/koKR/TechSupport.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/2/D/2D5FCBDC79EF7AB28EFFA382C855B379 --create-dirs -o 'Data/enUS/AccountBilling.url'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/4/1/41971F1E990EFACEB2FEE40A04457FEC --create-dirs -o 'Data/enUS/Credits_CT.html'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/B/8/B8446D3D6F34A651412BFA58A8198DE8 --create-dirs -o 'Data/enUS/Documentation/Manual.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/7/970217A0E99BE82453F356AED05120EA --create-dirs -o 'Data/enUS/Documentation/Manual_TBC.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/6/D/6DA468B76BD2D9C6A80E5CC723BC44F9 --create-dirs -o 'Data/enUS/Documentation/Manual_WLK.pdf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/7/5/75223C9860C6CFFB1A2C63FBE58B4EC2 --create-dirs -o 'Data/enUS/realmlist.wtf'
curl http://blizzard.vo.llnwd.net:80/o16/content/repair/wow/9/3/93801B6A68034E514D30138BA0783C02 --create-dirs -o 'Data/enUS/TechSupport.url'
```


To get the rest data you may use [WowRegeneration](https://github.com/The-Cataclysm-Preservation-Project/wowregeneration).
Because of legal reasons there will be no torrent or hosting of a full client. Use the provided tools to retrieve the original data from Retail servers.
To get the rest data you may use [WowRegeneration](https://github.com/The-Cataclysm-Preservation-Project/wowregeneration).
Because of legal reasons there will be no torrent or hosting of a full client. Use the provided tools to retrieve the original data from Retail servers.