**Q: What are these `exports`, `module.exports` and `export`, `export default`?**

* **for node**: `exports` and `module.exports`
* **for es6**: `export`, `export default`, and **`import`**
* **for both node and es6**: `require`

Node.js treats each file as a separate module (see [official docs](https://nodejs.org/api/modules.html)), and different files/modules do not share the namespace. Each file/module has an "API" for access called **module.exports**. `module.exports` is an object `{}`, and `exports` provides a way to write into that object. For example, `exports.name = 1;` will modify `module.exports` to be `{name:1}`.

In ES6 JS, `export` and `export default` are the equivalent to Node's `exports` (see [MDN docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)):
>  There are two different types of export, **named and default**. You **can have multiple named exports** per module **but only one default export**.

Named export need to specify the **same** name during `import`, but default export can be imported under _any_ name. 

```javascript
let k; export default k = 12; // in file test.js

import m from './test' // note that we have the freedom to use import m instead of import k, because k was default export

console.log(m);        // will log 12
```

**`require()`** works for both Node and ES6. In Node, `require()` is linked to the `module.exports` object.


**Q: How does the `package.json`'s scripts interact with the `react-scripts`?**

This project is bootstrapped with Facebook's [Create-React-App](https://github.com/facebook/create-react-app). And `react-scripts` is a key dependency library for `create-react-app`, it is the **portal for any customized configuration setup**. The scripts that `react-scripts` run are specified in `/node_modules/react-scripts/scripts/`. So when you run scripts in the `package.json`:
```javascript
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
```
You are asking `react-scripts` to run the scripts like `/node_modules/react-scripts/scripts/start.js` or `/node_modules/react-scripts/scripts/build.js` to do tasks like:
- set up a `webpack-dev-server`
- set up an http server based on `express`
- ESlint and babel etc...









