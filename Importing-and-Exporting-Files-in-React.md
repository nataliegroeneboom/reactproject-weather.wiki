You have two types of exports - **named exports** and **default exports**.  

### Named Export

With named export if you want to import a variable from a file into the root folder, **app.js**.  In **export.js** you can write `export { variable1, variable2 }` and in **app.js** at the top of the file `import { variable1, variable2 } from ./export.js`

### Default Export
Difference with the default export is that you do not have to grab it by name.  You can only have one export per file.  `export default {variable}` You can replace the variable with the function return. In the import you don't need curly braces.  `import variable from ./export`.  Note, you can call it whatever you want when you import default as there is only one default per file, i.e. you can say `import whatsTheName from ./export` 