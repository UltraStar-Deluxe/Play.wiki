# Download and Install UltraStar Play
Download the latest version for your operating system from [here](https://github.com/UltraStar-Deluxe/Play/releases/latest).

## Installation - Windows
Unzip the archive and start `UltraStar Play.exe` — no further installation needed.

## Installation - Linux
Unzip the archive and start the `UltraStar Play` executable — no further installation needed.

## Installation - MacOS
- Unzip the archive and execute the `UltraStar Play.app` file.
- There is a known issue ([#249](https://github.com/UltraStar-Deluxe/Play/issues/249), [#256](https://github.com/UltraStar-Deluxe/Play/issues/256)) with file permissions on some MacOS versions.
    - To fix it, run the following commands from a terminal:
        ```
        chmod +x UltraStar\ Play.app && chmod +x UltraStar\ Play.app/Contents/MacOS/UltraStar\ Play
        xattr -dr com.apple.quarantine UltraStar\ Play.app
        ```
      

## Installation - Android
Download the apk file. Then open the apk file from your browser app or file system app to install it.
- If prompted, allow permissions to
    - (a) install software from unkown sources
    - (b) install software from your current app (typically your browser app or file system app)
    - Note that these steps are needed because the pre-release apk is not yet available as a trusted app verified by the Google Play Store