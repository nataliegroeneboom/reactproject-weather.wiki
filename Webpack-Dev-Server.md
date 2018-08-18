`yarn add webpack-dev-server` 

In webpack.config:

`devServer: {
      contentBase: path.join(__dirname, 'public'),
      historyApiFallback: true
    }`