First up, obviously:

```
  npm install --save-dev jsx-control-statements
```

### Babel Plugin
This is much easier to use than the other methods, and the code that it runs is better too, so I'd definitely recommend
this if you're running Babel.

How to use the plugin depends on how you configure Babel:

#### Node Require Hook
```
require("babel/register")({
  plugins: ["jsx-control-statements/babel"]
});
```

#### CLI
```
babel --plugins jsx-control-statements/babel script.js
```

#### .babelrc
```
{
  "plugins": ["jsx-control-statements/babel"]
}
```

#### Babelify
```
browserify({
  // etc etc
  transform: [
    babelify.configure({
      plugins: ["jsx-control-statements/babel"]
    })
  ]
});
```