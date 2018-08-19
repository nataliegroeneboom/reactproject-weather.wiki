### Altering package.json for production
within scripts account for both, development environment and production with `"build:dev":"webpack", "build:prod":"webpack -p",`

The -p flag sets webpack for production reducing the size of the bundle file. 

To further make adjustments to the webpack configuration in production, in the package.json file adjust `"build:prod" : "webpack -p env production"` Wrap the webpack.config in a function passing a variable env.  Add the ternary operator to the devtools source map, allowing us to load a sourcemap better for production.  The webpack.config file should look similar to below: 

`const path = require('path');`

`const ExtractTextPlugin = require('extract-text-webpack-plugin');`

`module.exports = (env) => {`

 `const isProduction = env === 'production';`

  `const CSSExtract = new ExtractTextPlugin('styles.css');`

  `return {`

    `entry: './src/app.js',`
    `output: {
      path: path.join(__dirname, 'public'),`
      `filename: 'bundle.js'
    },`
    `module: {`
      `rules: [{`
       `loader: 'babel-loader',`
        `test: /\.js$/,`
        `exclude: /node_modules/`
      `}, {`

        `test: /\.s?css$/,`
        `use: CSSExtract.extract({
          use: [
            {
              loader: 'css-loader',
              options: {
                sourceMap: true
              }
            },
            {
              loader: 'sass-loader',
              options: {
                sourceMap: true
              }
            },
          ]
        })
      },
      {
        test: /\.(png|jpg|jpeg|gif)$/,
        use: [
          {
            loader: 'file-loader',
            options: {
              name: '[path][name].[ext]'
            }
          }
        ]
      }
    ]
    },
    plugins: [
      CSSExtract
    ],
    devtool: isProduction ? 'source-map' : 'inline-source-map',
    devServer: {
      contentBase: path.join(__dirname, 'public'),
      historyApiFallback: true
    }
  };
};`
