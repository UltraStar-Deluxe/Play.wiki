This guide has been written for people who want to contribute to UltraStar Play. A basic understanding of the Unity Editor is assumed.
If you are new to Unity, you might want to start with an [introduction to Unity](https://github.com/UltraStar-Deluxe/Play/wiki/First-Steps-With-the-Unity-Game-Engine).

# UI Toolkits: Unity UI, IMGUI, UIElements

There are different [UI toolkits](https://docs.unity3d.com/Manual/UIToolkits.html) in Unity, namely `Unity UI`, `IMGUI` and `UIElements`.

### Unity UI (uUI)

The current user interface of UltraStar Play uses the [Unity UI system](https://docs.unity3d.com/Manual/UISystem.html) (aka. uUI) that has been introduced with Unity 4.6 ([see below](#unity-ui)).

### IMGUI

In earlier versions of Unity the so called [Immediate Mode GUI (IMGUI)](https://docs.unity3d.com/Manual/GUIScriptingGuide.html) was the only officially supported UI system. IMGUI is a code-driven GUI system that is mainly intended as a tool for programmers. It should only be used for debugging purposes.

### UIElements

A new UI system called [UIElements](https://docs.unity3d.com/2020.1/Documentation/Manual/UIElements.html) is developed by Unity at the moment. UIElements is not yet released for in-game UI (only for Editor UI). In [this blog post](https://forum.unity.com/threads/uielements-roadmap-update.784388/), they decided to postpone a preview release for in-game UIElements until Unity version 2020.1.

When UIElements is ready it will probably the way to go when creating in-game UI. UIElements implements a subset of CSS (notably flexbox layout from the yoga project). From the documentation:

> UIElements is still in active development. It is poised to become the recommended UI toolkit for both in-game and Unity Editor UI development. Until then, there are some features that are available in Unity UI and IMGUI that are not in UIElements.

Thus for now the UI of UltraStar Play will be developed with uUI.

# First steps with Unity UI
<a name="unity-ui"></a>

If you are new to the Unity UI then you might be interested in the following intoductory tutorials and documentation.
- https://noobtuts.com/unity/ui
- https://www.raywenderlich.com/6570-introduction-to-unity-ui-part-1
- https://learn.unity.com/tutorial/live-sessions-on-ui#5c7f8528edbc2a002053b4b0
- https://docs.unity3d.com/Manual/UISystem.html

## RectTransformHelper

The Inspector changes the fields that are shown for a RectTransform, depending on how the anchor is set. This can be irritating, for example because sometimes the absolute pixel size is not show and thus cannot be set in the inspector.

Therefore, the RectTransformHelper has been created. It is a simple script that exposes these values as public variables to the inspector. The RectTransformHelper synchronizes its values with the actual RectTransform.

%TODO: add image%

The fields represent the following values:
- AnchorMin: `rectTransform.anchorMin`
- AnchorMax: `rectTransform.anchorMax`
- Pivot: `rectTransform.pivot`
- Local Position: `rectTransform.position`
- Anchored Position: `rectTransofrm.anchoredPosition`
- Size Delta: `rectTransform.sizeDelta`
- Size: `(rectTransform.rect.x, rectTransform.rect.y)`

## Creating Scalable UIs

Most of the time you can think of a RectTransform as defined by its anchorMin, and anchorMax where sizeDelta and anchoredPosition are zero. When anchoredPosition is zero and sizeDelta is zero, then the corners of the RectTransform are at the position of its anchors. The anchors define how a RectTransform will scale relative to its parent. Thus, such a configuration defines the size and position relative to its parent, which results in a UI that scales with the available screen space.

% TODO: explain menu items for "anchors to corners" and "corners to anchors" %

% TODO examples and exercises %

## Instantiate a new RectTransform at runtime

Creating a new UI component at runtime should always be done with the Instantiate method that also defines the parent of the new Transform. Otherwise (when the parent is set after it has been instantiated), the RectTransform values might be changed to keep the size and position relative to its original parent, which is usually not the intended behaviour. For example the `transform.localScale` values can change when changing the parent.

```
// Good:
RectTransform myNewInstance = GameObject.Instantiate(myInstancePrefab, theParentTransformForTheNewInstance);

// Bad:
RectTransform myNewInstance = GameObject.Instantiate(myInstancePrefab);
myNewInstance.transform.SetParent(theParentTransformForTheNewInstance);
```