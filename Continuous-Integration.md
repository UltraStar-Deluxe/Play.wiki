# Overview

TravisCI is used as buildbot.

The configration can be found in [.travis.yml](https://github.com/UltraStar-Deluxe/Play/blob/master/.travis.yml) and the [travis folder](https://github.com/UltraStar-Deluxe/Play/tree/master/tools/travis).

For any event targeting the master branch, Travis will run the before_install steps, then the job task. For every build target, it will pull a docker container with installed Unity and try to build the Project.

Unity build is based on https://github.com/Unity-CI/unity3d-ci-example and also uses the docker container template from that github organization.
See here for available docker images:

- https://hub.docker.com/r/unityci/editor/tags (newer)
- https://hub.docker.com/r/gableroux/unity3d/tags (older)

Unity license content is stored in the secrets area of TravisCI project configuration. Thereby, the content is encoded as base64 because Travis had issues with some of the characters of the original file.

# Build Artifacts

The result will be uploaded to a Amazon AWS S3 bucket which so far never reached its limit of free storage space or free download traffic, so no need to worry about that. Builds and other uploaded stuff are automatically deleted after two months or so.

The download URL for the builds will be logged at the end of a successful build.

TravisCI build only uploads build results of the master branch to the S3 bucket, not any results of a pull request.
Otherwise it would be very easy to get the S3 secret as well as other secrets which can be set in the project page on TravisCI.

# Unity Version Upgrade

The Unity license is bound to a specific hardware configuration and Unity version.
Thus, when changing the docker image for a new Unity version, then a new license has to be activated and stored in TravisCI (environment variable UNITY_LICENSE_CONTENT).

Manual Unity license activation is done in two steps
- get license request (.alf file)
    - this file contains the hardware configuration and so on for which Unity will create a license
- get activated license response (.ulf file)
    - https://license.unity3d.com/manual upload the .alf file
        - if you get an error message: `Non-whitespace before first tag. Line: 0 Column: 1 Char: 㼼` then read the workaround from this thread: https://forum.unity.com/threads/i-cant-create-a-unity-license.1001648/

The activated license must then be stored in TravisCI in the UNITY_LICENSE_CONTENT environment variable as base64 encoded text (without line breaks)

- using bash: `base64 -w 0 "./Unity_v2020.x.ulf"`
- or using Powershell:

```
$byteArray = [IO.File]::ReadAllBytes('Unity_v2020.x-uniinject-buildbot.ulf')
[Convert]::ToBase64String($byteArray) > '.\Unity_v2020.x.ulf.base64'
```

During a build, [before_script.sh](https://github.com/UltraStar-Deluxe/Play/blob/master/tools/travis/before_script.sh) will decode the base64 string and then save the activated license file to the correct location for the Unity installation of the docker image.

### Get License Request 

To get the correct license request for the Unity installation of the docker image, someone has to start this Unity installation. Therefore, docker is needed.

- Install docker on your Linux machine
    - or on windows you can
        - activate Windows Subsystem for Linux 2 (WSL)
        - install docker desktop and activate the WSL 2 backend
        - install and start an Ubuntu version from the Windows Store
        - [see here](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers) for details
- pull the docker image `docker pull gableroux/unity3d:2020.1.5f1`
- Create the following file as `run_docker.sh` (if you only have a console, then you can use "nano" command line editor `nano "run_docker.sh"`)

```
UNITY_VERSION=2020.1.5f1
docker run -it --rm \
-e "UNITY_USERNAME=ultrastar.play.buildbot@gmail.com" \
-e "UNITY_PASSWORD=THE_PASSWORD" \
-e "UNITY_SERIAL=AN-EXAM-PLE-SERIA-LKEY-1234" \
-e "TEST_PLATFORM=linux" \
-e "WORKDIR=/root/project" \
-v "$(pwd):/root/project" \
gableroux/unity3d:$UNITY_VERSION \
bash
```
Note that UNITY_SERIAL is not relevant. The example value works fine.

- execute the file to start the docker image `sh run_docker.sh`
- execute the following command from inside the running docker image `/opt/unity/Editor/Unity -logFile /dev/stdout -batchmode -nographics -manualActivation -username "$UNITY_USERNAME" -password "$UNITY_PASSWORD"`

You should find output similar to the following:
![screenshot](images/license-request.png)

- copy the XML content of the request (without `<?xml version="1.0" encoding="UTF-8"?>`)
- save the request as `Unity_v2020.alf` (or similar for your version)

Using this file, you can continue with the manual activation on https://license.unity3d.com/manual

Afterwards, encode the received activated license file (.ulf file) as base64 (without line breaks) and store this in the UNITY_LICENSE_CONTENT environment variable on TravisCI.