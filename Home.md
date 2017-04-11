# vs-script-commands wiki

## Table of contents

1. [Changes](#changes-)
   * [Since version 2.x](#since-version-2x-)

## Changes [[&uarr;](#table-of-contents)]

### Since version 2.x [[&uarr;](#settings-)]

Since Version 2 there is an important change in the execution of scripts by a custom command:

All scripts are wrapped into a [Promise](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise):

```javascript
var vscode = require('vscode');

vscode.commands.registerCommand('myCommand', function() {
    return new Promise(function(resolve, reject) {
        try {
            // your script is executed here
            //
            // at the end, the 'resolve()' callback is
            // called and the result of your 'execute()'
            // is submitted to that callback
            //
            // IF YOU RETURN A PROMISE:
            // the result or the error value of your Promise
            // will be submitted to 'resolve()' and 'reject()'
            // automatically
        }
        catch (e) {
            reject(e);  // catch any exception and submit
                        // it to 'reject()' callback
        }
    });
});
```

This makes it possible now to also use the error callback of [executeCommand](https://code.visualstudio.com/docs/extensionAPI/vscode-api#_commands) function, if you call your command from code, e.g.:

```javascript
var vscode = require('vscode');

vscode.commands.executeCommand('myCommand').then(function(res) {
    // result of your script is stored in 'res' now
}, function(err) {
    // handle error
});
```

**In most cases there should be NO problem**, if you use script that are written for Version 1.x, **but you should check this out first!**
