# Step by step guide 

First check this [guide](https://github.com/martin-corevski/react-basics-redux/wiki/DIY-repository-setup)

## Install

- [workbox](https://developers.google.com/web/tools/workbox/modules/workbox-webpack-plugin)
- [workbox inject function](https://developers.google.com/web/tools/workbox/guides/codelabs/webpack#inject)

```
npm i -D workbox-webpack-plugin

# Or with yarn
yarn add workbox-webpack-plugin -D
```
- This enables the use of workbox toolbox for PWA by Google. Creates service worker once Webpack finishes building, or better said it should be used as the last plugin in webpack.config.js
[More on workbox](https://developers.google.com/web/tools/workbox/modules/workbox-cli)
- Some [more help](https://codelabs.developers.google.com/codelabs/workbox-indexeddb/index.html?index=..%2F..%2Findex#0) from Google Codelabs.

## Webpack config updates

- Update the **webpack.config.js** file.

```
const WorkboxPlugin = require('workbox-webpack-plugin')

// In the plugins section add this code as the last plugin
new WorkboxPlugin.InjectManifest({
 swSrc: './src/sw.js',
 swDest: 'sw.js'
})

// Update the copy-webpack-plugin part as well
const copyWebpackPlugin = new CopyWebpackPlugin(
  [
    { from: '../favicon.ico' },
    { from: 'assets/icons/*.png' },
    { from: '../public/manifest.json', to: 'manifest.json' }
  ],
  { copyUnmodified: true }
)
```
- This will transfer static files such as the **manifest.json** file and all of the icons for functional PWA.
- I'm using **InjectManifest** workbox function because I have created a service worker base file under **src/sw.js**.