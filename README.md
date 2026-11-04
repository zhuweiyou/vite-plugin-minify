# vite-plugin-minify

[![npm version](https://img.shields.io/npm/v/vite-plugin-minify.svg)](https://www.npmjs.com/package/vite-plugin-minify) [![npm downloads](https://img.shields.io/npm/dm/vite-plugin-minify.svg)](https://www.npmjs.com/package/vite-plugin-minify)

Minify html in production

## Usage

```bash
npm install vite-plugin-minify -D
```

```js
// vite.config.js
import { defineConfig } from 'vite'
import { ViteMinifyPlugin } from 'vite-plugin-minify'

export default defineConfig({
  plugins: [
    // input https://www.npmjs.com/package/html-minifier-next options
    ViteMinifyPlugin({}),
  ],
})
```
