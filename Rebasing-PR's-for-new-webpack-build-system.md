- File contents no longer need to be wrapped in an IIF as webpack scopes files internally
    > Keeping an IIF will result in a runtime error (double scoped)

- `"use strict";` is no longer required
    > ES6 modules are automatically strict-mode. Also `ng-annotate` no longer requires it for injecting dependencies.

- With the exception of `$`, `jQuery`, and `window.jQuery` global variables no longer exist. `RV` currently works but will likely be removed with `v2.0.0`.

Use ES6 module loading instead: https://hacks.mozilla.org/2015/08/es6-in-depth-modules/

``` js
// Example before webpack: 
saveAs(blob, `${fileName}.png`);

// Now:
import FileSaver from 'file-saver';
FileSaver.saveAs(blob, `${fileName}.png`);
```

- Directive templates must be required at the top of the file

```js
const templateUrl = require('./my-template.html');
...
function rvMyTemplate() {
    return {
        restrict: 'E',
        ...
        templateUrl
    };
}
```

Note that the following is wrong:

```js
function rvMyTemplate() {
    return {
        restrict: 'E',
        ...
        templateUrl: require('./my-template.html')
    };
}
```

The `require` is conditional on `rvMyTemplate()` executing which means the require will be executed on runtime, which will fail, horribly. AMD modules are not hoisted like ES6 modules. Why are we using two types of loaders? Good question - this will likely change in the future, but for now, continue to use require.

### If your changes contain a new file(s)

Webpack builds a dependency tree by starting at some input file (ours is `src/app/app-loader.js`) and traversing dependencies recursively. Therefore all files need to be imported somewhere. UI files can be added to `src/app/ui/ui-loader.js`. Similarly `core`, `geo`, and `layout` have their own loaders.

> Failing to import a file will omit it from the final bundled source and the viewer will not be able to find it.

### If your changes delete a file(s)

Make sure to delete the import statements when removing a file. 
> Forgetting to delete the import statement will result in a compile time error

### If you need to include a new npm package

Run `npm install --save dependency-name` as usual. Then import the dependency like you would a new file. Dependencies should be imported in the:

- `src/app/app-loader.js` file if they are global DOM modules - that is they need to attach to the viewer DOM or a major portion of it. 

- respective file that is calling the package 

> importing a module in multiple files does not duplicate the module, so build size is not affected. 
> Bonus points: only import the package export functions you are using. i.e. `import { add, subtract } from 'math';
> Webpack will only include the functions you import reducing build size.

Tests and eslint will be added in the coming days/weeks.
