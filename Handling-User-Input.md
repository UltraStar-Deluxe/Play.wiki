With the current (Unity 2019.2) input system in Unity it is not easy to create a consistent user experience.
The same hardware controller (e.g. XBox 360 controllers) on different OS (e.g. Windows and Linux) can have completely different button mappings.

Unity supports platforms with very different concepts to user input. Mouse and keyboard dominate the desktop world, whereas on smartphones touch and gestures are used to control the device. There are also motion sensors and so on.
The current input system of Unity does not provide a unified approach to handle all these inputs.

Luckily a **new input system** has been developed by Unity that tackles these issues. And after several years with a waiting community the new input system seems to be stable and out of preview in Unity 2020.1. Check out the promising [talk from the Unity blog](https://blogs.unity3d.com/2019/10/14/introducing-the-new-input-system/).

So in conclusion, handling user input in UltraStar Play will focus on keyboard and mouse for now until the project migrates to the upcoming Unity release.