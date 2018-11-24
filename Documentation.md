## Introduction

`attheme-js@2.0.0`'s API was designed to prevent any invalid themes. With this
in mind, it checks everything that methods receive, and throws if any parameter
is invalid. For instance, it checks that colors have `red`, `green`, `blue` and
`alpha`, and that they have only those channels. It also checks that that the
values are integers and that they're in the range [0, 255].

Also, `attheme-js` copies all color values before setting them in the theme or
returning from the theme. It is also in terms of preventing invalid themes. One
might, for example, set a valid value for a variable and then change it to an
invalid one, but `attheme-js` won't have the invalid value.

`attheme-js` was rewritten in TypeScript and the declaration files are provided,
so many errors related to types can be prevented during development.

## Module structure

Here's a list of submodules of `attheme-js` you can use.

- attheme-js/lib/
  - [index](#attheme-js)
  - [types.d.ts](#types)
  - defaultThemes/
    - [default](#defaultthemesdefault)
    - [blue](#defaultthemesblue)
    - [darkBlue](#defaultthemesdarkblue)
    - [dark](#defaultthemesdark)
  - tools/
    - [objectToMap](#toolsobjecttomap)
    - [themeToObject](#toolsthemetoobject)
    - node/
      - [fromFile](#toolsnodefromfile)
      - [toFile](#toolsnodetofile)
    - browser/
      - [fromFile](#toolsbrowserfromfile)
      - [toBlob](#toolsbrowsertoblob)

Submodules in the `tools` directory are not used by `attheme-js` and are
intended to simplify some work you may face.

Other files are not intended to be external and you should not use them.

### Types

If you ever need to use some of interfaces `attheme-js` defines, you may import
`attheme-js/lib/types`. Here's what it exports:

```ts
interface Color {
  red: number;
  green: number;
  blue: number;
  alpha: number;
}

type Theme = Map<string, Color>;

type ColorSignature = "hex" | "int";

interface AtthemeOptions {
  defaultValues?: Theme;
};
```

## `attheme-js`

```ts
import Attheme from "attheme-js";
```

### `new Attheme(contents?: string | null, options?: AtthemeOptions | null)`

Constructs a new `Attheme` instance.

If `contents` is a string, the constructor will parse them and add the variables
(and wallpaper, if present) to the theme.

If `options.defaultValues` is a `Map`, then all the variables from
`options.defaultValues` will be copied to the theme. It is proccessed before
processing `contents`.

### `Attheme#getWallpaper(): string | null`

Returns the wallpaper of the theme. If it's not present, it returns `null`.

### `Attheme#setWallpaper(newWallpaper: string): void`

Sets `newWallpaper` as the theme's wallpaper.

### `Attheme#hasWallpaper(): boolean`

Returns a boolean whether the theme has a wallpaper.

### `Attheme#deleteWallpaper(): void`

Deletes the wallpaper from the theme.

> *Important note:* the methods above don't work `chat_wallpaper`. In .attheme
> files, the image wallpaper is stored separately from the color value of
> `chat_wallpaper`.

### `Attheme#get(variable: string): Color | null`

Returns a *copy* of the value of `variable`. If it's defined in the theme, then
`null` is returned.

### `Attheme#set(variable: string, value: Color): void`

Sets a *copy* of `value` as the value of `variable`.

### `Attheme#has(variable: string): boolean`

Returns a boolean whether the theme has `variable`.

### `Attheme#delete(variable: string): void`

Deletes the `variable` in the theme.

### `Attheme#getVariablesAmount(): number`

Returns the amount of variables defined in the theme.

### `Attheme#getVariablesList(): string[]`

Returns an array of names of variables defined in the theme.

### `Attheme#@@iterator()`

This is a generator that yields all the theme's variable, with the type
`[string, Color]`. The first element in the tuple is the variable name and the
second one is a *copy* of the value of the variable.

#### Examples of `Attheme#@@iterator()`

This is how you iterate over a theme:

```ts
const theme = new Attheme(/* ... */);

for (const [variable, color] of theme) {
  console.log(variable, `has the value`, color);
}
```

You may copy all the variables from the theme this way:

```ts
const theme = new Attheme(/* ... */);
const variablesCopy = new Map(theme);

console.log(variabliesCopy.entries().next()); // [variable name, its value]
```

### `Attheme#toString(colorSignature: ColorSignature = "int"): string`

Serializes the theme to the .attheme type.

#### Examples of `Attheme#toString`

```ts
const theme = new Attheme(/* ... */);
fs.writeFile(`theme.attheme`, String(theme));
```

```ts
const theme = new Attheme(/* ... */);
fs.writeFile(`theme.attheme`, theme.toString(`hex`)); // Uses HEX
```

## `defaultThemes/default`

```ts
import defaultValues from "attheme-js/lib/defaultThemes/default";
```

Provides the default theme's variable values.

## `defaultThemes/blue`

```ts
import blue from "attheme-js/lib/defaultThemes/blue";
```

Provides the default Blue theme's variable values.

## `defaultThemes/darkBlue`

```ts
import darkBlue from "attheme-js/lib/defaultThemes/darkBlue";
```

Provides the default Dark Blue theme's variable values.

## `defaultThemes/dark`

```ts
import dark from "attheme-js/lib/defaultThemes/dark";
```

Provides the default Dark theme's variable values.

## `tools/objectToMap`

```ts
import objectToMap from "attheme-js/lib/tools/objectToMap";
```

### `objectToMap(object: object): Map<string, any>`

Convert an object to a `Map`. This is useful for using old themes with the
`options.defaultValues` parameter of `new Attheme()`.

#### Example of `objectToMap`

```ts
const object = {
  divider: {
    red: 100,
    green: 100,
    blue: 100,
    alpha: 100,
  },
};

const theme = new Attheme(null, {
  defaultValues: objectToMap(object),
})
```

## `tools/themeToObject`

```ts
import themeToObject from "attheme-js/lib/tools/themeToObject";

const IMAGE_KEY = Symbol.for(`image`);

interface ObjectTheme {
  [key: string]: Color;
  [IMAGE_KEY]?: string;
}
```

### `themeToObject(theme: Attheme): ObjectTheme`

Converts a new theme into an old one. This is useful for working with code that
only knows the old API.

#### Examples of `themeToObject`

```ts
const newTheme = new Attheme(/* ... */);
const oldTheme = themeToObject(newTheme);

await toTDesktopTheme(oldTheme); // Does something like this exist?
```

## `tools/node/fromFile`

```ts
import fromFile from "attheme-js/lib/tools/node/fromFile";
```

### `fromFile(path: string, options?: AtthemeOptions): Promise<Attheme>`

Asynchroniously reads the theme from the file  at `path`. Note that the path is
given to `fs.readFile` as it is, which reads the file relatively to
`process.cwd()`.

The `options` parameter is passed to `new Attheme` directly.

This function will read the theme at the given path correctly so the wallpaper
won't spoil.

#### Examples of `node/fromFile`

```ts
const themePath = process.argv[2];

fromFile(themePath)
  .then((theme) => {
    // ...
  });
```

## `tools/node/toFile`

```ts
import fromFile from "attheme-js/lib/tools/node/fromFile";
```

### `toFile(theme: Attheme, path: string, colorSignature?: ColorSignature): Promise<void>`

Asynchronously writes the theme to the file at `path`.

#### Examples of `node/to`

```ts
const theme = new Attheme(null, {
  defaultValues,
});

toFile(theme, `The best most coolest theme.attheme`)
  .then(() => console.log(`Saved the theme!`));
```

## `tools/browser/fromFile`

```ts
import fromFile from "attheme-js/lib/tools/browser/fromFile";
```

### `fromFile(file: File, options?: AtthemeOptions): Promise<Attheme>`

Reads the theme from the file opened by the user, e.g. via `<input type="file">`
or Drag'n'Drop. The `options` parameter is passed to `new Attheme` directly.

This function will read the theme at the given path correctly so the wallpaper
won't spoil, which is a common mistake.

#### Examples of `browser/fromFile`

```ts
const input = document.querySelector(`[name="theme"]`);

input.addEventListener(`change`, async () => {
  for (const file of input.files) {
    const theme = await fromTheme(file);

    // ...
  }
});
```

## `tools/browser/toBlob`

```ts
import toBlob from "attheme-js/lib/tools/browser/toBlob";
```

### `toBlob(theme: Attheme, name: string, colorSignature?: ColorSignature): string`

Serializes the theme and generates a `Blob` which you can use to download the
theme.

#### Examples of `browser/toBlob`

```ts
const theme = new Attheme(null, {
  defaultValues,
});

const link = document.createElement(`a`);

link.href = toBlob(theme, `The best theme ever`);
link.click();
link.remove();
```
