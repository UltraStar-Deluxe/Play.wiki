Follow these steps to compile and run the unity project from source code:
- install Unity 2019.2.x (select to also install Visual Studio - default options (if you prefer Visual Studio Code, that is fine too))
- install a git client (for example [Github Desktop](https://desktop.github.com/))
- get [this](https://github.com/UltraStar-Deluxe/Play) git repository
- run the `download-dependencies.sh` shell script in the tools folder
    - if you are on Windows, you can run this script from git-bash or a similar Unix shell emulation (e.g. Cygwin, Cmder, ...). Call the script as `sh download-dependencies.sh`
    - the script will download code into the Assets/Plugins folder of Unity ("UltraStar Play > Assets > Plugins")
- open the UltraStar Play folder of this repository in the previously installed Unity Editor
- open the menu "File" and select Build&Run