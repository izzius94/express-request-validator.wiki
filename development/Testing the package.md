[[_TOC_]]

## Running unit test

To run the unit test simply one of the following commands.

**If you use npm:**
```
    npm run test
```

**If you use yarn:**
```
    yarn test
```


# Running debug
## Visual studo code
To debug the package in Visul Studio code just add `launch.json` in the folder `.vscode`
```json
{
    "version": "0.2.0",
    "configurations": [{
        "name": "Mocha test",
        "type": "node",
        "request": "launch",
        "program": "${workspaceFolder}/node_modules/mocha/bin/_mocha",
        "args": [
            "--exit",
            "-r",
            "ts-node/register",
            "${workspaceFolder}/test/**/*.ts"
        ],
        "cwd": "${workspaceFolder}",
        "internalConsoleOptions": "openOnSessionStart",
        "skipFiles": [
            "<node_internals>/**",
            "node_module/**"
        ]
    }]
}
```
[Previous](./Conventions) [Next](./Generating the docs)
