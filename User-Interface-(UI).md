This guide has been written for people who want to contribute to UltraStar Play. A basic understanding of the Unity Editor is assumed.
If you are new to Unity, you might want to start with an [introduction to Unity](https://www.raywenderlich.com/7514-introduction-to-unity-getting-started-part-1-2).

# UI Toolkits: Unity UI, IMGUI, UIElements

# This wiki page is work-in-progress

There are different [UI toolkits](https://docs.unity3d.com/Manual/UIToolkits.html) in Unity, namely `Unity UI`, `IMGUI` and `UIElements`.

### Unity UI (uUI)

The current user interface of UltraStar Play uses the [Unity UI system](https://docs.unity3d.com/Manual/UISystem.html) (aka. uUI) that has been introduced with Unity 4.6.

### IMGUI

In earlier versions of Unity the so called [Immediate Mode GUI (IMGUI)](https://docs.unity3d.com/Manual/GUIScriptingGuide.html) was the only officially supported UI system. IMGUI is a code-driven GUI system that is mainly intended as a tool for programmers. It should only be used for debugging purposes.

### UIElements

A new UI system called [UIElements](https://docs.unity3d.com/2020.1/Documentation/Manual/UIElements.html) is developed by Unity at the moment. UIElements is not yet released for in-game UI (only for Editor UI). In [this blog post](https://forum.unity.com/threads/uielements-roadmap-update.784388/), they decided to postpone a preview release for in-game UIElements until Unity version 2020.1.

When UIElements is ready it will probably the way to go when creating in-game UI. UIElements implements a subset of CSS (notably flexbox layout from the yoga project). From the documentation:

> UIElements is still in active development. It is poised to become the recommended UI toolkit for both in-game and Unity Editor UI development. Until then, there are some features that are available in Unity UI and IMGUI that are not in UIElements.

Thus for now the UI of UltraStar Play will be developed with uUI.

# First steps with Unity UI

Recommended tutorials
- https://noobtuts.com/unity/ui
- https://www.raywenderlich.com/6570-introduction-to-unity-ui-part-1
- https://learn.unity.com/tutorial/live-sessions-on-ui#5c7f8528edbc2a002053b4b0
- https://docs.unity3d.com/Manual/UISystem.html