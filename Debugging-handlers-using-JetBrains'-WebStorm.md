# Debugging handlers using **cloudscript-engine** and jetbrains' WebStorm
This tutorial shows a brief example on how to debug your handlers using **cloudscript-engine**'s and jetbrains' WebStorm IDE.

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
int this example, **src** is the directory that contains **index.js**, a module that exports your handlers as described [here](https://github.com/StarbreezeStudios/cloudscript-engine/wiki/Debugging-handlers-using-cloudscript-engine/_edit)
As all handlers are also contained in **src** directory, **cloudscript-engine** will be watching your files and
reload as soon as there are changes on them.
The **--inspect** option will enable debugging on your running engine.

## Attaching to **cloudscript-engine** process for debugging
* In your menu bar, press **Add configuration..**

[[images/AddConfiguration.png]]

* A dialog named **Run/Debug Configuration** appears.

[[images/RunDebugConfigurations.png]]

* Press the **+** sign button at the top left, and select the **Attach to Node.js/Chrome** option. Name It as desired and leave the rest of the options by default.

[[images/AttachToNodeOption.png]]
 
* Exit this dialog with the **OK** button

* Add as many break points as desired on your handlers' code
[[images/AddBreakpoints.png]]

* Attach to **cloudscript-engine** process starting the debugger with the green **bug** button.

[[images/StartDebugging.png]]

* **cloudscript-engine** command line output should show ```Debugger attached``` to let you know debugger is attached and ready.

[[images/DebuggerAttached.png]]

* As soon as your client executes a CloudScript call and it reaches the code where you put your breakpoint, the debugger will pause the execution and the line of the breakpoint will highlight. The debugger tab activates and your debugging symbols are ready for you.

[[images/BreakPointInterruption.png]]


