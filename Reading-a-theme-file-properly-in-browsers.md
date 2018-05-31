If you're working with .attheme files in a browser, you might need to read the file from user. The first thought in your mind might look like:
```js
const reader = new FileReader();
reader.onload = () => {
  // do something with reader.results…
}
reader.readAsText(file);
```
But this is not the correct way to do it. If you read the file the way above, and the theme has an image as `chat_wallpaper`, it won't be read correctly because images are written as binary. For correct reading, you need to read the file as a buffer array. Here's the code you might use:
```js
const readFile = (file) => new Promise((resolve, reject) => {
  const reader = new FileReader();

  reader.onload = () => {
    const chars = new Uint8Array(reader.result);
    const length = chars.length;

    let content = ``;

    for (let i = 0; i < length; i++) {
      content += String.fromCharCode(chars[i]);
    }

    resolve(content);
  };
  reader.onerror = () => reject(new Error(`Couldn't read the file`));

  reader.readAsArrayBuffer(file);
});
```