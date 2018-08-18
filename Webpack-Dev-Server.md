`yarn add webpack-dev-server` 

In webpack.config:

`devServer: {
      contentBase: path.join(__dirname, 'public'),
      historyApiFallback: true
    }`

In package.json file within scripts add/change:

`"dev-server": "webpack-dev-server",`

`"build": "webpack",`

removing --watch as its now redundant (as now using dev-server). 

