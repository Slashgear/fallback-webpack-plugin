# Fallback webpack plugin

Plugin that simplifies module replacement with a fallback.

> [!WARNING]
>
> **This plugin is deprecated and no longer maintained.** It only works with webpack 4 and crashes the build with webpack 5.
> With webpack 5, use the built-in [`resolve.alias`](https://webpack.js.org/configuration/resolve/#resolvealias) option instead.

## Migrate to `resolve.alias`

Since webpack 5, an alias accepts a list of paths: webpack uses the first one that exists. This gives you the same fallback, with no plugin.

Before:

```js
plugins: [new FallbackWebpackPlugin("config", "customerA", "default")];
```

After:

```js
const path = require("path");

const variant = "customerA";

// List every directory that contains a "default" directory and its variants.
const directories = ["src/config", "src/group/config"];

module.exports = {
  resolve: {
    alias: Object.fromEntries(
      directories.map((directory) => {
        const fallback = path.resolve(__dirname, directory, "default");
        const replacement = path.resolve(__dirname, directory, variant);

        return [fallback, [replacement, fallback]];
      })
    ),
  },
};
```

Your imports do not change: keep importing from the `default` directory.

The plugin found these directories by itself. With `resolve.alias`, you have to list them.

## Legacy usage (webpack 4 only)

### Install

```
npm i --save-dev fallback-webpack-plugin
```

```
yarn add --dev fallback-webpack-plugin
```

### Usage

```js
const FallbackWebpackPlugin = require("fallback-webpack-plugin");

module.exports = {
  entry: "index.js",
  output: {
    path: __dirname + "/dist",
    filename: "index.bundle.js",
  },
  plugins: [
    new FallbackWebpackPlugin(
      "branchDirectory",
      "currentVariant",
      "fallbackDir"
    ),
  ],
};
```

## License

[MIT](LICENSE) © [Antoine Caron](https://github.com/Slashgear)
