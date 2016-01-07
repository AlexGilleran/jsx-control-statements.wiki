First up, obviously:

```
  npm install --save-dev jsx-control-statements
```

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