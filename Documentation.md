# `new Attheme(themeContent, defaultVariablesValues)`
###### or `new Attheme(themeContent, fillWithDefaults)` (only in browsers)
Creates a new Attheme object.
- `themeContent` (String)  
  Previously read theme's content.
- `defaultVariablesValues` (Object)  
  An object with default values of variables. Variables will have values form the object if the theme doesn't have them changed.
- `fillWithDefaults` (Boolean) *Browsers only*  
  Whether variables must have default values. This requires `defaultVariablesValues` to be defined in `window`, if it's not, an exception is thrown. If default values is not `defaultVariablesValues`, pass the object instead of `fillWithDefaults`.

## Returned value
```js
Attheme {
  windowBackgroundWhite: {
    red: 255,
    green: 255,
    blue: 255,
    alpha: 255
  },
  ...
}
```

## Examples
### Creating an empty theme
```js
const emptyTheme = new Attheme();
```
### Creating a theme from .attheme
```js
let themeContent = readUsersThemeSomehow();
const theme = new Attheme(themeContent);
```
### Creating a default theme
```js
const defaultTheme = new Attheme(null, defaultVariablesValues);
```

# `Attheme.asText(theme, shorthand)`
Returns the theme's content as a string for further saving as *.attheme*.
- `theme` (Object)  
  An object with the theme's variables
- `shorthand` (String)  
  Either `"int"`, `"hex"` or `"auto"`. Whether values must be written as signed integers, hexademical or the shortest value among them. If not speciifed, `"auto"` is used.

## Returned value
```js
`windowBackgroundWhite=-1
windowBackgroundWhiteBlackText=#212121`...
```

## Examples
```js
let themeContent = Attheme.asText(theme);

// do something with the theme's content…
```

# `Attheme.IMAGE_KEY`
Returns the `@@image` key for getting the theme's wallpaper.
## Examples
```js
const themeWallpaper = theme[Attheme.IMAGE_KEY];

// do something with the wallpaper…
```

# `theme.asText(shorthand)`
A simpler way to get the theme's content as a string.