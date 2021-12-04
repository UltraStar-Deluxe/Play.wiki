This guide has been written for people who want to contribute to UltraStar Play. A basic understanding of the Unity Editor is assumed.
If you are new to Unity, you might want to start with an [introduction to Unity](https://github.com/UltraStar-Deluxe/Play/wiki/First-Steps-With-the-Unity-Game-Engine).

# UI Toolkits: Unity UI, IMGUI, UIElements

There are different [UI toolkits](https://docs.unity3d.com/Manual/UIToolkits.html) in Unity, namely `Unity UI`, `IMGUI` and `UIElements`.

**NOTE: UltraStar Play is currently migrating from uUI to UIToolkit (#231)**

### Unity UI (uUI)

The current user interface of UltraStar Play uses the [Unity UI system](https://docs.unity3d.com/Manual/UISystem.html) (aka. uUI) that has been introduced with Unity 4.6 ([see below](#unity-ui)).

### IMGUI

In earlier versions of Unity the so called [Immediate Mode GUI (IMGUI)](https://docs.unity3d.com/Manual/GUIScriptingGuide.html) was the only officially supported UI system. IMGUI is a code-driven GUI system that is mainly intended as a tool for programmers. It should only be used for debugging purposes.

### UIToolkit

A new UI system called [UIToolkit](https://docs.unity3d.com/2020.1/Documentation/Manual/UIElements.html) (formerly UIElements) is developed by Unity at the moment. UIToolkit should be released for in-game UI in 2021 or 2022.

UIToolkit implements a subset of CSS (notably flexbox layout from the yoga project). From the documentation:

> UIElements is still in active development. It is poised to become the recommended UI toolkit for both in-game and Unity Editor UI development. Until then, there are some features that are available in Unity UI and IMGUI that are not in UIElements.

Thus, at the moment most of the UI of UltraStar Play has been developed with uUI.

**NOTE: UltraStar Play is currently migrating from old Unity UI to UIToolkit (#231)**

# First steps with Unity UI
<a name="unity-ui"></a>

**NOTE: UltraStar Play is currently migrating from old Unity UI to UIToolkit (#231)**

If you are new to the Unity UI then you should first read some intoductory tutorials and documentation:
- https://noobtuts.com/unity/ui
- https://www.raywenderlich.com/6570-introduction-to-unity-ui-part-1
- https://learn.unity.com/tutorial/live-sessions-on-ui#5c7f8528edbc2a002053b4b0
- https://docs.unity3d.com/Manual/UISystem.html

## EventSystem

The UI system requires an EventSystem component in the scene.
A GameObject with such an EventSystem is part of the CommonSceneObjects prefab that is added to every scene. Thus, there is no need to add an additional EventSystem to the scene when there is already an instance of the CommonSceneObjects.

## RectTransformHelper

The Inspector changes the fields that are shown for a RectTransform, depending on how the anchor is set. This can be irritating, for example because sometimes the absolute pixel size is not show and thus cannot be set in the inspector.

Therefore, the RectTransformHelper has been created. It is a simple script that exposes these values as public variables to the inspector. The RectTransformHelper synchronizes its values with the actual RectTransform.

[[images/ui/2020-01-06 14_57_22-RectTransformHelper.png]]

The fields represent the following values:
- AnchorMin: `rectTransform.anchorMin`, the left (x) and bottom (y) anchor values (in percent of the parent)
- AnchorMax: `rectTransform.anchorMax`, the right (x) and upper (y) anchor values (in percent of the parent)
- Pivot: `rectTransform.pivot`, the pivot (in percent of the parent)
- Local Position: `rectTransform.localPosition`, the local position inside in the parent (in pixels)
- Anchored Position: `rectTransofrm.anchoredPosition`, the position difference compared to the anchors (in pixels)
- Size Delta: `rectTransform.sizeDelta`, the size difference compared to the anchors (in pixels)
- Size: `(rectTransform.rect.x, rectTransform.rect.y)`, the absolute size (in pixels)

## Layout Groups

Unity UI comes with a layout system and some Layout Groups, namely HorizontalLayoutGroup, VerticalLayoutGroup, GridLayoutGroup. These Layout Groups implicitly use values from the LayoutElement Component for calculations.

Recommendations for typical layout:
* Use menu items under `Tools/LayoutGroups` to create Layout Groups and Layout Element.
    * This will add the corresponding Component to all GameObjects in the current selection.
    * When using these menu items, the Components are configured so that the elements are evenly distributed in a HorizontalLayoutGroup / VerticalLayoutGroup.
* Every GameObject that is a direct child of a HorizontalLayoutGroup or VerticalLayoutGroup should have a LayoutElement component.
    * LayoutElement is used implicitly to calculate the layout. If it is not available then other (most of the time not desired) default values will be used.
* Only use `Flexible Width` and `Flexible Height` of LayoutElement. Other values of LayoutElement should be checked and set to 0.
    * This will result in a layout that adapts to different screen sizes.
* GridLayoutGroupCellSizer specifies the number of rows and columns for a GridLayoutGroup.
* Put the LayoutGroups on dedicated GameObjects with names HLayout, VLayout or GridLayout.
* You can use an empty GameObject to add space (or padding / spacing of LayoutGroup).
* Do not forget to set the anchors of the LayoutGroup's RectTransform (menu item `Tools/Anchors to corners`). Otherwise the LayoutGroup itself might not adapt to different screen resolutions.

For more details on Unity Layout in general and advanced uses, see [Unity Layout Groups Explained](https://www.hallgrimgames.com/blog/2018/10/16/unity-layout-groups-explained)

## Creating UIs for Different Resolutions

The CanvasScaler Component on the Canvas should be set to "Scale With Sceen Size".

Furthermore, the anchors of a RectTransform should be set properly.
The anchors are defined relative to the parent.
This determines how a RectTransform scales with its parent, also when using different aspect ratios.

Most of the time you can think of a RectTransform as defined by its anchorMin and anchorMax where sizeDelta and anchoredPosition are zero.
When sizeDelta and anchoredPosition are zero, then the corners of the RectTransform are at the position of its anchors. Thus, such a configuration defines the size and position relative to its parent, which results in a UI that scales with the parent.

### Move "anchors to corners" and "corners to anchors"

In the Unity Editor, a RectTransform can be moved, rotated, scaled and so on. Per default the controls change the _corners_ of a RectTransform. Thus, a good workflow to position UI components is to first position the RectTransform's corners until the desired result for the current resolution is achieved. Afterwards move the anchors to the corners, such that the RectTransform will scale with its parent.

A menu item has been added that performs this task. The action can also be triggered via `Alt+A`. Similarly, the action of the other direction "move corners to anchors" can be triggered via `Alt+C`.

[[images/ui/2020-01-06 20_09_34-menuitem-anchors-to-corners.png]]

<table>

<tr>
<th>Before: anchors and corners differ</th>
<th>After "move anchors to corners"</th>
<th>After "move corners to anchors"</th>
</tr>

<tr>
<td>[[images/ui/2020-01-06 20_14_50-anchors-and-corners-differ.png]]</td>
<td>[[images/ui/2020-01-06 20_14_59-after-move-anchors-to-corners.png]]</td>
<td>[[images/ui/2020-01-06 20_15_48-after-move-corners-to-anchors.png]]</td>
</tr>
</table>

### Test Different Resolutions

Do not forget to test the behaviour of the UI with different aspect ratios and absolute resolutions in the Game View.

[[images/ui/2020-01-06 20_04_10-main-scene-aspect-ratio-16-9.png]]

[[images/ui/2020-01-06 20_04_09-main-scene-aspect-ratio-1-1.png]]

You should also simulate high DPI resolutions. Unity will calculate the positions and sizes for the high DPI and then scale the result in the game view of the Unity Editor to your monitor's DPI.

[[images/ui/16x9-recording-options.png]]

[[images/ui/16x9-4k-recording-options.png]]

## Instantiate a new RectTransform at runtime

Creating a new UI component at runtime should always be done with the Instantiate method that also defines the parent of the new Transform. Otherwise (when the parent is set after it has been instantiated), the RectTransform values might be changed to keep the size and position relative to its original parent, which is usually not the intended behaviour. For example the `transform.localScale` values can change when changing the parent.

```
// Good:
RectTransform myNewInstance = GameObject.Instantiate(myInstancePrefab, theParentTransformForTheNewInstance);

// Bad:
RectTransform myNewInstance = GameObject.Instantiate(myInstancePrefab);
myNewInstance.transform.SetParent(theParentTransformForTheNewInstance);
```

## Raycast Target

Most UI components can interact with pointer events, such as a mouse clicks or touch gestures on mobile. For example Image, Text, and Button can receive events when the pointer enters, exists, drags, or clicks on it. See the documentation on [IPointerEnterHandler](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/EventSystems.IPointerEnterHandler.html) for details.

However, the UI component will only receive these events when `Raycast Target` is enabled in the inspector.
[[images/ui/2020-01-06 20_48_15-raycast-target-in-text.png]]

When multiple enabled Raycast Targets are positioned on top of each other, then only the topmost Raycast Target will receive the events. For example a Text component above an Image can prevent the Image from receiving mouse events. Similarly, an unexpected OnPointerExit event can be received on the Image when the pointer enters the Text (assuming that the text is smaller than the image).

As a rule of thumb, only the UI components that actually do something with pointer events should have `Raycast Target` enabled.

## Scrolling

In the Unity UI, scrolling is implemented by a combination of different components. A ScrollRect has a Viewport and Content. The Viewport is used as a mask (i.e. to hide pixels outside of the viewport).

The Content is the GameObject where the stuff that should be scrollable is added to. For example consider a scrollable list of items. The items would be children of the Content.

[[images/ui/2020-01-06 21_03_48-scrollview-hierarchy-example.png]]

The area that can be scrolled is the Content. Thus, the Content should be as big as the sum of the size of its children. Otherwise scrolling will not work. This is why a ContentSizeFitter component is needed on the Content GameObject.

[[images/ui/2020-01-06 21_03_58-scrollview-content-inspector-example.png]]

### ContentSizeFitter and InputField

There is an issue with the ContentSizeFitter component. It does not work with the text of an InputField (the size does not change, no matter how many lines are in the InputField). Use the script `HeightOfInputFieldContentSizeFitter` instead if you want to create a scrollable InputField.

[[images/ui/2020-01-06 21_13_11-scrollview-content-size-exceeds-viewport.png]]

As alternative, use a TextMesh Pro InputField (TMP_InputField). The TextMesh Pro Components come with proper scrolling support. This Component is also used for the song editor lyrics.

## Event Handling with UniRx

UltraStar Play is using the library [UniRx](https://github.com/neuecc/UniRx). It provides a reactive stream API for Unity, including the UI components. This makes writing code to update and listen to UI components easier and more consistent.

If you want to listen for UI events, then look for methods that end with `...AsObservable` and subscribe to these observables.

Examples: 

```
using UniRx;
...
public Button closeButton;

void Start() {
    closeButton.OnClickAsObservable().Subscribe(_ => Close());
}
```

```
using UniRx;
...
public Toggle saveBackupToggle;

void Start() {
    saveBackupToggle.isOn = settings.SongEditorSettings.SaveCopyOfOriginalFile;
    saveBackupToggle.OnValueChangedAsObservable().Subscribe(OnToggleValueChanged);
}

private void OnToggleValueChanged(bool newValue)
{
    settings.SongEditorSettings.SaveCopyOfOriginalFile = newValue;
}
```

## Sprite Atlas

A Sprite Atlas is used as a performance optimization. The Unity engine needs less draw calls to render a scene when the images share the same texture. A SpriteAtlas is a collage of multiple images on a single texture such that these images can be rendered in a single draw call.

This short video explains it on an example: https://www.youtube.com/watch?v=3hgkLcNeCes

Another issue that prevents combination of draw calls (even when images use the same texture) is the order of rendering.
The order in which the Canvas is rendered is determined by the order of the GameObjects. A new batch is needed every time the texture changes in the hierarchy.

Note that this includes Text Components because the texture of the font is different than the texture of the SpriteAtlas.

## Exercises

### Create an overlay menu that opens via button click

Create a GameObject for the overlay. Its first child should be a background Image in the same size that has `Raycast Target` enabled. The Raycast Target will prevent pointer events from reaching any interactable component behind the overlay.

The overlay should be deactivated at first. This can be achieved by setting the GameObject's active state to false (this is the checkbox in the Inspector next to the GameObject's name).

Add a button that opens the overlay.

```
public Button openOverlayButton;
public RectTransform overlay;

void Start() {
    openOverlayButton.OnClickAsObservable()
        .Subscribe(_ => overlay.gameObject.SetActive(true));
}
```

Add a button to close the overlay.

```
public Button closeOverlayButton;
public RectTransform overlay;

void Start() {
    closeOverlayButton.OnClickAsObservable()
        .Subscribe(_ => overlay.gameObject.SetActive(false));
}
```

Add other controls to the overlay menu as you please.

Now, arrange the RectTransforms to create a pleasing UI by positioning their corners. Afterwards move the anchors to the corners (`Alt+A`) such that the overlay menu will work with all resolutions.

Test the overlay menu with different resolutions.

### Instantiate a RectTransform and make it at least 10% the width of the Screen

```
public RectTransform myCoolPrefab;
public RectTransform parentForNewInstances;

void Start() {
    RectTransform newInstance = GameObject.Instantiate(myCoolPrefab, parentForNewInstances.transform);

    // Move anchors to use the full size of the parent.
    newInstance.anchorMin = new Vector2(0, 0);
    newInstance.anchorMax = new Vector2(1, 1);
    // Move corners to anchors
    newInstance.anchoredPosition = Vector2.zero;
    newInstance.sizeDelta = Vector2.zero;

    // Make at least 10% the size of the screen.
    float minWidthInPixels = Screen.width * 0.1f;
    if (newInstance.rect.width < minWidthInPixels)
    {
        newInstance.SetSizeWithCurrentAnchors(RectTransform.Axis.Horizontal, minWidthInPixels);
    }
}
```

### Make a horizontal bar that fills up over time (like a health bar)

The hierarchy in the inspector should be:

    ScoreBarFrame
        |- ScoreBarFilling

We want to position the ScoreBarFilling inside of the frame. It should start left and extend to the right.

    // This is meant to be a script on the ScoreBarFilling GameObject.
    ...
    public int score;
    private int maxScore = 120;

    private RectTransform rectTransform;

    void Awake() {
         rectTransform = GetComponent<RectTransform>();
    }

    void Update() {
        if(score < maxScore) {
            score++;
            PositionRectTransform((float)score / maxScore);
        }
    }

    private void PositionRectTransform(float xPercent) {
        // Move anchorMin to lower left corner of its parent
        rectTransform.anchorMin = new Vector2(0, 0);
        // Move anchorMax to use the full height of the parent, and use xPercent of its width
        rectTransform.anchorMin = new Vector2(xPercent, 1);
        // Move corners to anchors
        rectTransform.anchoredPosition = Vector2.zero;
        rectTransform.sizeDelta = Vector2.zero;
    }

Understanding anchorMin and anchorMax is important.
For practice, you can make the health bar start on the right side and extend it to the left side. You can also make a vertical bar that starts at the bottom and extends to the top. Or make it start in the middle and extend to both sides.