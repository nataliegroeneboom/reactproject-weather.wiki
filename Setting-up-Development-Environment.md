
Firstly you need to install open source server manager [node.js](https://nodejs.org/en/), package manager [npm](https://www.npmjs.com/) and dependency manager [yarn](https://yarnpkg.com/en/).  Yarn can be installed with npm with the command `npm install -g yarn`.

### Setting up Babel Globally
Babel is a JavaScript compiler converting ECMAScript 2015+ to an older version of javascript for older browsers or environments.  Babel can also convert JSX to React Create.element calls making code much cleaner.  
`yarn global add babel-cli` this allows access to the command line interface so to use babel complier

### Setting up project dependencies
After creating a project folder cd into it and add the following dependencies:-
`yarn init` Sets up yarn as the projects dependency manager.  Allowing us to specify local dependencies.
`yarn add babel-preset-react` for jsx conversion
`yarn add babel-preset-env` for ES 2015-2017 js.  Note this creates node modules folder holding all the dependencies you installed for the project.  If you were to delete the node_module folder, you can run the command `yarn install`, this will install the dependencies package.json file.  

### Installing Webpack 
Webpack is a module bundler, managing the dependencies of different javascript files and compiling many js files into one js file: bundle.js. And Webpack can run babel for us. 
`yarn add webpack` to add webpack.  In package.json file add :

`scripts: {`

`"build": "webpack"}`

Create a file called **webpack.config.js**.  Add to the file and tell webpack where the root js file resides using entry.  With output we need to tell Webpacke where the output will go and what name to give it.  With the path, it needs to be an absolute path so we use `__dirname` and join it with the node.js module path.  In order for us to have access the path method we need to state it at the top of the **webpack.config** file.  

`const path = require('path')` 

`module.exports = { `
`entry: '/.src/app.js',`

`output: {path: path.join(__dirname, 'public'), filename: 'bundle.js' }`
`}`

Now you can run the command `yarn run build` and webpack will run the app.js file.  And you can change the index.html file to run the bundle.js scripts file `<script src="/bundle.js"></script>`

In **package.json** file you can change `"build": "webpack --watch",` to tell webpack to watch the file and update the browser and when you run the command `yarn run build`, and if you visit the app in 8080 and change the file the browser will update automatically. If you want to break your files into additional javascript/react files you can do that.  My input file is app.js and you can import other by adding at the top of **app.js** `import WeatherState from './components/WeatherState';` (file residing in components folder).  In doing so when you run `yarn run build`, webpack loads app.js and WeatherState.js.  