Creation of Themes has been prepared in the project for
- Colors
    - See ThemeableColor, ThemeableHue, ThemeableSelectable
- Images
    - See ThemeableImage
- Audio
    - See ThemeableAudio

# Theme Hierarchy
A theme can have a parent theme. This way, themes form a hierarchy.
- If a resource is not found in the theme, then it is searched in the parent theme.
- The available themes are specified in StreamingAssets/Themes/Themes.xml

# StreamingAssets
Themeing in UltraStar Play makes use of Unity StreamingAssets.
- StreamingAssets are placed by Unity in a readable location on the target platform.
- On desktop platforms, it is a simple folder inside the built game folder such that users can modify these files directly.

# Colors
Colors for a theme are specified in Colors.properties inside of the theme's folder.
Properties files is a simple file format for key-value-pairs. The key and value are separated by an equals sign.

The key (or name) of a color uses the same naming conventions as [I18N keys](https://github.com/UltraStar-Deluxe/Play/wiki/Translations,-Internationalization-(I18N)): use camelCase. Hierarchy in the name is separated by an underscore.

The colors are specified as RGB or RGBA hexadecimal values with a leading hash (#)
Example: `myCoolColor = #ff00ff`

## Referencing Colors
It has been implemented that Colors can reference other colors (also from parent themes).
Use the dolar sign to reference another color name.
Example:
```
mainColor = #ff00ff
accentColor = #ff0000

buttonColor_normal = $mainColor
buttonColor_pressed = $accentColor 
```

## Editing Colors
Some text editors can show colors directly next to the hex value, which makes editing colors easier.
For example, Visual Studio Code has this feature.

![edit-color-in-vs-code](images/vscode-color-editor.png)

# Themeables
The Themable Component and its subclasses are used to reference theme resources.

For example, use ThemeableColor together with an Image Component, to change the image's color.

# Referencing Theme Resources from Code
The ThemeManager provides static methods to access resources of the current theme, namely `GetColor`, `GetSprite`, `GetAudioClip`.
The R class holds constants to reference color names and files inside the Themes folder.

Example:
```
Color32 myCoolColor = ThemeManager.GetColor(R.Color.myCoolColor);
Sprite myCoolSprite = ThemeManager.GetSprite(R.Image.myCoolSprite);
```

To generate the R class, use the menu item `R class > Create all C# constants`.