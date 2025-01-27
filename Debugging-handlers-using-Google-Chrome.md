# Debugging handlers using **cloudscript-engine** and Google Chrome
This tutorial shows a brief example on how to debug your handlers using **cloudscript-engine**'s and Google Chrome inspector

## Running **cloudscript-engine**
At this point you should have your **cloudscript-engine** installed as a dependency of your project. See [README.md](https://github.com/StarbreezeStudios/cloudscript-engine/blob/master/README.md) If you need help installing and setting it up.

From the command line, run **cloudscript-engine**:

```bash
csengine run -t YOUR_TITLE src --inspect --monitor
Debugger listening on ws://127.0.0.1:9229/66ae6f58-bb6d-4405-92a3-7c715097b0f4
For help, see: https://nodejs.org/en/docs/inspector
Cloudscript Engine running at http://localhost:3000
Monitoring changes on src
```
In this example, **src** is the directory that contains **index.js**, a module that exports your handlers as described [here](https://github.com/StarbreezeStudios/cloudscript-engine/wiki/Debugging-handlers-using-cloudscript-engine/_edit)
As all handlers are also contained in **src** directory, **cloudscript-engine** will be watching your files and
reload as soon as there are changes on them.
The **--inspect** option will enable debugging on your running engine.

## Attaching to **cloudscript-engine** process for debugging
* In Chrome, navigate to `chrome://inspect`. The inspection page appears.

[[images/ChromeInspect.png]]

* Push the **inspect** link To open the Chrome debugger.
* **cloudscript-engine** command line output should show ```Debugger attached``` to let you know debugger is attached and ready.

[[images/DebuggerAttached.png]]

* Go to **Sources** Tab, then **Filesystem** and press the **+** sign to add folder to workspace.

[[images/GoogleInspector.png]]

* When requested for permission to access to source files, press allow.
* Now you can open any handler and add breakpoints. Chrome's debugger is ready for you.

[[images/ChromeBreakpoints.png]]

