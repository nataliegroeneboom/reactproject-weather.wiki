Create a folder in the root called **server** and within create a file **server.js**.

Add express `yarn add express` and in server.js import express `const express = require('express');`

And set express module to app by adding `const app = express();` .  The server.js:

const path = require('path');

const express = require('express');

const app = express();

const publicPath = path.join(__dirname, '..', 'public');

const port = process.env.PORT || 3000;

app.use(express.static(publicPath));

app.get('*', (req, res) => {

  res.sendFile(path.join(publicPath, 'index.html'));

});

app.listen(port, () => {

  console.log('Server is up!');
});