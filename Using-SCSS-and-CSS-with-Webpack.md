### Webpack with CSS
`yarn add css-loader` allows Webpack to load in CSS.
`yarn add style-loader` takes the css in javascript and adds it to the DOM by injecting a <style> tag. 

In webpack.config add additional rule:
`{
        test: /\.s?css$/,
          use: [
              loader: 'css-loader',
              loader: 'style-loader',
          ]
      },`

use keyword in webpack allows us to pass more than one loader in an array.  Now you need to import it to the app.js `import './styles/styles.css'`.  Note that the styles file resides in the src/styles folder.  

### Webpack with SCSS
`yarn add sass-loader` allows Webpack to load SCSS.  
`yarn add node-sass` converts sass to css

In webpack.config add `loader : 'sass-loader'` to the rules, the scss files are already accounted in the test.  Just convert the file styles.css to styles.scss to use SCSS.  
### Add CSS Reset
First install normalise.css `yarn add normalize.css` and above the styles file import in app.js add `import 'normalize.css/normalize.css'`. 