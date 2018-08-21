Create a folder in the root called **server** and within create a node file called **server.js**.

Add express `yarn add express` and in server.js import express `const express = require('express');`

And set express module to app by adding `const app = express();` .  The server.js:

const path = require('path');

const express = require('express');

const app = express();

const publicPath = path.join(__dirname, '..', 'public');



app.use(express.static(publicPath));

app.get('*', (req, res) => {

  res.sendFile(path.join(publicPath, 'index.html'));

});

app.listen(3000, () => {

  console.log('Server is up!');
});

You start up the production build with `yarn run build:prod` so that all of the production assets are in place, you can run `node server/server.js`, and visit localhost3000 and you should see your site.