`yarn add babel-plugin-transform-class-properties`

Configure it in .babelrc

`"plugins": [
    "transform-class-properties",
  ]`

This allows us to use the new syntax and not having to set up constructor functions to define properties

`class OldSyntax{
  constructor(){
    this.name = 'Natalie';
  }
}
const oldSyntax = new OldSyntax();`

`class NewSyntax{
  name = 'Natalie'
}`
`const newsyntax = new NewSyntax();`