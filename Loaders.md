### PLEASE SEE THE [DOCS](https://bootstrap-vue.js.org/docs) for updated version. Information here may be outdated!

You'll need to configure the webpack style loader. Check out the plugin documentation here: https://github.com/webpack-contrib/style-loader.

Also, here is the webpack 2 documentation of that: https://webpack.js.org/guides/asset-management/#loading-css


Example webpack.config.js:
```js
var path = require('path')
var webpack = require('webpack')

module.exports = {
  // additiona config here
  module: {
    rules: [
      {
        test: /.vue$/,
        loader: 'vue-loader',
        options: {
          loaders: {
             // Since sass-loader (weirdly) has SCSS as its default parse mode, we map
             // the "scss" and "sass" values for the lang attribute to the right configs here.
             // other preprocessors should work out of the box, no loader config like this necessary.
             'scss': 'vue-style-loader!css-loader!sass-loader',
             'sass': 'vue-style-loader!css-loader!sass-loader?indentedSyntax'
          }
          // other vue-loader options go here
       }
    },
    {
      test: /.js$/,
      loader: 'babel-loader',
      exclude: /node_modules/
    },
    {
      test: /\.scss?$/,
      loaders: ['style-loader', 'css-loader', 'sass-loader']
    },
    {
      test: /\.css?$/,
      loaders: ['style-loader', 'css-loader', 'sass-loader']
    },
    // Other rules here
  ]
};
```
