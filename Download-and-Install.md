# Download and Install UltraStar Play
Download the latest version for your operating system from [here](https://github.com/UltraStar-Deluxe/Play/releases/latest).

### Installation - Windows
Unzip the archive and start `UltraStar Play.exe` — no further installation needed.

### Installation - Linux
Unzip the archive and start the `UltraStar Play` executable — no further installation needed.

### Installation - MacOS
- Unzip the archive and execute the `UltraStar Play.app` file.
- There is a known issue ([#249](https://github.com/UltraStar-Deluxe/Play/issues/249), [#256](https://github.com/UltraStar-Deluxe/Play/issues/256)) with file permissions on some MacOS versions.
    - To fix it, run the following commands from a terminal:
        ```
        chmod +x UltraStar\ Play.app && chmod +x UltraStar\ Play.app/Contents/MacOS/UltraStar\ Play
        xattr -dr com.apple.quarantine UltraStar\ Play.app
        ```

### Installation - Android
Download the apk file. Then open the apk file from your browser app or file system app to install it.
- If prompted, allow permissions to
    - (a) install software from unkown sources
    - (b) install software from your current app (typically your browser app or file system app)
    - Note that these steps are needed because the pre-release apk is not yet available as a trusted app verified by the Google Play Store

# Download and Install from Source Code
Follow these steps to compile and run the Unity project from source code:

### Install Unity
- Install Unity. The required version can be found [here](https://github.com/UltraStar-Deluxe/Play/blob/master/UltraStar%20Play/ProjectSettings/ProjectVersion.txt).
    - Select an IDE (e.g. Visual Studio Code or Visual Studio)

### Clone the Git Repository
- Install Git
    - On Windows, [GitForWindows](https://gitforwindows.org/) is recommended
    - You may also want to install a Git client, for example [Github Desktop](https://desktop.github.com/)
- Clone the UltraStar Play [Git repository](https://github.com/UltraStar-Deluxe/Play): `git clone https://github.com/UltraStar-Deluxe/Play.git`

### Download Dependencies
- Run the `tools/download-dependencies/download-dependencies.sh` shell script
    - If you are on Windows, you can run this script from `git-bash` or a similar Unix shell emulation (e.g. Cygwin, Cmder, ...). Call the script as `sh download-dependencies.sh`
        - Note that `git-bash` is installed as part of [GitForWindows](https://gitforwindows.org/)
    - This script will download code into `UltraStar Play/Assets/Plugins`

### Build and Run
- Open the `UltraStar Play` folder of the cloned repository from the previously installed Unity Editor
- Open the menu "File" and select Build&Run

### System Requirements
- Windows 7 SP1+, macOS 10.13+, Ubuntu 18.04+, Android 4.4 (API 19)+, iOS 12+
    - For more details, see the [Unity documentation](https://docs.unity3d.com/Manual/system-requirements.html#player)
- Speakers and microphones (e.g. headset, USB mic, UltraStar Play Companion App, [WO Mic](https://wolicheng.com/womic), etc.)
