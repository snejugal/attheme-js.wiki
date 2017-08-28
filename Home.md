Attheme-js is a little framework for working with .attheme files in JS.
# What it supports
- Signed ints as values of variables are supported;
- HEX shorthand (`#rrggbb` and `#aarrggbb`) as values of variables are supported;
- Images as a chat wallpaper are supported.
# Usage
```js
// creating a theme
let themeContent =
        "windowBackgroundWhite=#e8f5e9\n" +
        "actionBarDefault=-11751600";
const theme = new Attheme(themeContent);

// changing its content
theme.chat_outBubble = {
  red: 76,
  green: 175,
  blue: 80,
  alpha: 192
};
theme.windowBackgroundGray.green = 230;

// getting the theme's content as text
themeContent = theme.asText();
```

# Documentation
See the documentation [here](/SnejUgal/attheme-js/wiki/documentation).
# Helpful stuff
See stuff like correct file reading [here](/SnejUgal/attheme-js/wiki/helpful-stuff).