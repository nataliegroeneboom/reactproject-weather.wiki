In order to see which file is causing the error its useful to use Webpacks sourcemap.  In the webpack.config file use the development friendly sourcemap and add this line of code.  

`devtool: 'cheap-module-eval-source-map'`