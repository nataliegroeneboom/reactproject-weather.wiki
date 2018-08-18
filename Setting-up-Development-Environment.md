## Setting up your Development Environment

Firstly you need to install open source server manager [node.js](https://nodejs.org/en/), package manager [npm](https://www.npmjs.com/) and dependency manager [yarn](https://yarnpkg.com/en/).  Yarn can be installed with npm with the command `npm install -g yarn`.

### Setting up Babel Locally
Babel is a JavaScript compiler converting ECMAScript 2015+ to an older version of javascript for older browsers or environments.  Babel can also convert JSX to React Create.element calls making code much cleaner.  
`yarn global add babel-cli` this allows access to the command line interface so to use babel complier

### Setting up project dependencies
After creating a project folder cd into it and add the following dependencies:-
`yarn init` Sets up yarn as the projects dependency manager.  Allowing us to specify local dependencies.
`yarn add babel-preset-react` for jsx conversion
`yarn add babel-preset-env` for ES 2015-2017 js
