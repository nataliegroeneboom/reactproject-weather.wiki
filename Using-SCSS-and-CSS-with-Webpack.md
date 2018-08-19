### Webpack with CSS
`yarn add css-loader` allows Webpack to load in CSS.
`yarn add style-loader` takes the css in javascript and adds it to the DOM by injecting a <style> tag. 

In webpack.config add additional rule:
`{
        test: /\.s?css$/,
          use: [
              loader: 'css-loader',
              loader: 'sass-loader'
          ]
      },`

use keyword in webpack allows us to pass more than one loader in an array.  Now you need to import it to the app.js `import './styles/styles.css'`