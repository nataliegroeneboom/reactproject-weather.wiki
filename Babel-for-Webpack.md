`yarn add babel-core babel-loader` allows you to run babel from webpack.  

In webpack.config add the below code, this tells webpack to run the js files through babel :

  `module: {
      rules: [{
        loader: 'babel-loader',
        test: /\.js$/,
        exclude: /node_modules/
      }`

Now we need to tell webpack to run babel with the env and react presets.  Add a file called `.babelrc` and add:

`{
  "presets": ["env",
              "react"], 
}`

Now you are set to use jsx in your react app with Webpack. 

  