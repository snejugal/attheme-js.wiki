If you're working with .attheme files in a browser, you might need to read the file from user. The first way to read it might look like:
```js
const reader = new FileReader();
reader.onload = () => {
  // do something with reader.results…
}
```
But this is not the correct way to do it. If you read the file the way above, and the theme has an image as `chat_wallpaper`, it won't be read coreectly because images are written in bits. For correct reading, you'll need to read the file as a buffer array. Here's the code you might use:
```js
const readFile = (file) => {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();

    reader.onload = () => {
      const CHUNK_SIZE = 0x8000,
        chars = new Uint8Array(reader.result),
        length = chars.length;

      let content = "";

      for (let i = 0; i < length; i += CHUNK_SIZE) {
        let slice = chars.subarray(i, Math.min(i + CUNK_SIZE, length));
        content += String.fromCharCode.apply(null, slice);
      }

      resolve(contents);
    };
    reader.onerror = () => reject(new Error("Couldn't read the file"));

    reader.readAsArrayBuffer(file);
  }
}
```