In some cases, you may need defaults values of variables to make some features. You don't necessarily need to make them on your own — there's already the list made specially for attheme-js.

# Installing
```
npm install attheme-default-values
```
or download the file from the “Release” section.

## Using in Node.js
```js
const defaultVariablesValues = require("attheme-default-values");
```
## Using in browsers
```html
<script src="/path/to/default-variables-values.min.js" async>
```
# Using
```js
const defaultTheme = new Attheme(null, defaultVariablesValues);
```
```js
const defaultActionBarBackground = defaultVariablesValues.actionBarDefault;

// do sometihng…
```