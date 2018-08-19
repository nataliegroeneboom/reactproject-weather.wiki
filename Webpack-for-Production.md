### Altering package.json for production
within scripts account for both, development environment and production with `"build:dev":"webpack", "build:prod":"webpack -p",`

The -p flag sets webpack for production reducing the size of the bundle file.   

