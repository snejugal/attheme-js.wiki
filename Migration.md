`attheme-js@2.0.0` introduces a new API which is incompatible with the old one.
Here's how you migrate.

## Usage in browser

Unfortunately, we don't provide a bundled version of `attheme-js` anymore. You
may do it yourself; fortunately, we don't have dependencies.

## Default values

In `v1.x.x`, default values were passed as the second parameter:

```ts
new Attheme(``, defaultValues);
```

Since `v2.0.0`, the second parameter are options, and you should pass default
values as the `defaultValues` property on the options object:

```ts
new Attheme(null, {
  defaultValues,
});
```

You must also pass a `Map` instance instead of a plain object:

```ts
new Attheme(null, {
  defaultValues: new Map([
    [`divider`, {
      red: 0,
      green: 0,
      blue: 0,
      alpha: 0,
    }],
    // ...
  ]),
});
```

Fortunately, we provide a tool for converting a plain object to a map:

```ts
import Attheme from "attheme-js";
import defaultValues from "attheme-default-values";
import objectToMap from "attheme-js/lib/tools/objectToMap";

const theme = new Attheme(null, {
  defaultValues: objectToMap(defaultValues),
});
```

Note that `attheme-default-values` has been deprecated. Now you should use
`attheme-js/defaultThemes/default`, which exports the default theme already as
a map. We also provide `blue` and `dark` themes which are Telegram's default
Blue and Dark themes.

## Working with the theme

Since `v2.0.0`, variables are stored a different way. For getting variables, use
`Attheme#get`:

```ts
const theme = new Attheme(/* ... */);
const dividerColor = theme.get(`divider`);
```

To set a variable, use `Attheme#set`:

```ts
theme.set(`checkbox`, {
  red: 0,
  green: 0,
  blue: 0,
  alpha: 255,
});
```

To check whether the theme has a variable, use `Attheme#has`:

```ts
if (theme.has(`dialogBackground`)) {
  // ...
}
```

To delete a variable, use `Attheme#delete`:

```ts
theme.delete(`chat_wallpaper`);
console.log(theme.has(`chat_wallpaper`)); // false
```

For iterating over the theme, use `for of`:

```ts
for (const [variable, color] of theme) {
  // ...
}
```

Note that `Attheme#get` and `Attheme#@@iterator` return *copies* of
colors. Thus, you need to call `Attheme#set` to update the color.
Note that `Attheme#set` also *copies* the passed color before setting it
to the theme.

You can use `Attheme#getVariablesList` to get an array of set variables and
`Attheme#getVariablesAmount` to get the amount of set variables.

For getting the wallpaper, use `Attheme#getWallpaper`:

```ts
const wallpaper = theme.getWallpaper();
```

For setting a new wallpaper, use `Attheme#setWallpaper`:

```ts
theme.setWallpaper(`cats`);
```

For checking whether the theme has a wallpaper, use `Attheme#hasWallpaper`:

```ts
if (theme.hasWallpaper()) {
  // ...
}
```

To delete the wallpaper, use `Attheme#deleteWallpaper`:

```ts
theme.deleteWallpaper();
console.log(theme.hasWallpaper()); // false
```

## Serialization

In `v1.x.x`, `Attheme#asText` or `Attheme.asText` was used to serialize the
theme. Since `v2.0.0`, `Attheme#toString` serializes the theme.

```ts
fs.writeFile(`theme.attheme`, theme.toString());
```

Also since `v2.0.0`, only `"hex"` and `"int"` are allowed for the
`colorSignature`; `"auto"` is not allowed. The default value is now `"hex"`.

As a nice addition, you can use `String(theme)` for serialization.

## Working with code that uses the old API

`attheme-js@2.0.0` provides a tool for converting the new theme type into the
old one:

```ts
import Attheme from "attheme-js";
import themeToObject from "attheme-js/lib/tools/themeToObject";

const newTheme = new Attheme(/* ... */);
const oldTheme = themeToObject(newTheme);
```

The only downside of this tool is that it won't return an instance of `Attheme`.
