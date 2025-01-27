## Description
This document is intended to extend the **cloudscript-engine** [README.md](https://github.com/StarbreezeStudios/cloudscript-engine/blob/master/README.md) information.

## Table of contents
* [Project structure and handlers format](#project-structure-and-handlers-format)
    * [Project structure](#project-structure)
    * [Global variables resolution](#global-variables-resolution)
* [Setting up playfab client](#setting-up-playfab-client)
* [Build your project](#build-your-project)
* [Deploy your project](#deploy-your-project)
* [Forward method](#forward-method)
    * [Redirect](#redirect)
    * [Proxy](#proxy)
    * [Choosing the forward method](#choosing-the-forward-method)
* [Debugging handlers using cloudscript-engine](#debugging-handlers-using-cloudscript-engine)
* [Monitoring file changes](#monitoring-file-changes)
* [Scaffolding](#scaffolding-since-v0011)
    * [Initialize a new project](#initialize-a-new-project)
    * [Creating additional handlers](#creating-additional-handlers)
    * [Scaffolding options](#scaffolding-options)

## Project structure and handlers format
In order to use this framework have to organize your project and write your handlers in a specific way.

### Project structure.
As a suggestion, your project could have the following structure. The only requirement is that your **index.js** file must export an object with handlers' names as key and handlers' function as values.

```
.
+-- src
|   +-- index.js
|   +-- handlers
|       +-- sample_handler_1.js
|       +-- sample_handler_2.js
+-- test
+-- package.json
```

### Global variables resolution
Cloudscript code is intended to take some variables as globals as explained [here](https://docs.microsoft.com/en-us/gaming/playfab/features/automation/cloudscript/writing-custom-cloudscript)

These globals variables are:
* server
* http
* log
* currentPlayerId
* handlers
* script

As these variables are not available in local environment, cloudscript engine mocks some of them. Currently we only 
support the use of server, log and currentPlayerId variables.

### Simple handler example:

A simple handler is structured as in the following code snippet. <br>It exports a function that takes global variables and 
returns your final handler function. This last function has the common handler format, taking two arguments: **args** and **context**.
Within your function you have all these global variables available. You can use the same approach for aside functions 
injecting globals variables to them.

```js
"use strict";  

const SomeExternalFunction = require('./SomeExternalFunction');
  
module.exports = (globals) => (args, context) => {  
  const {server, log, currentPlayerId} = globals;
  const someExternalFunction = SomeExternalFunction(globals);

  const userInfoResult = server.GetUserAccountInfo({PlayFabId: currentPlayerId});  
  const userName = userInfoResult.UserInfo.TitleInfo.DisplayName;  

  log.debug("currentPlayerId: " + currentPlayerId);  
  log.debug("userInfoResult: " + JSON.stringify(userInfoResult));  
  log.debug("user name: " + userName);  
  log.debug("args: " + JSON.stringify(args));  

  return "Ok";  
};
```

## Setting up playfab client
You have to setup your client project to use http://localhost:3000 instead of the default playfab endpoint.

## Build your project
Build a single file package with all your handlers with.

```bash  
$ cloudscript build <source> [bundle_path] 
``` 
where **source** is the location of your **index.js** and **bundle_path** is the target bundle js file.

## Deploy your project
Deploy your shiny handlers to playfab with

```bash  
$ cloudscript upload [options] <title> [bundle_path]
``` 
where **title** is the playfab title you want to deploy your bundle to.

## Forward method.
When using **cloudscript-engine**, all your PlayFab calls are intercepted and handled accordingly.

Calls to `/Client/ExecuteCloudScript` are handled executing local handlers.

The rest of the calls are forwarded to actual PlayFab services.
**cloudscript-engine** provides two ways of doing it.
### Redirect 
This is de default option. With it, your client will receive a 307 redirection.
This redirection is handled internally at client side.
### Proxy 
With this option, **cloudscript-engine** does the call to PlayFab API internally and returns the result seamlessly.

### Choosing the forward method
To choose between forward methods, use the `--forward-method <method>` (or -f) choosing between `redirect` and `proxy`.

```nashorn js
csengine run --title <YOUR_TITLE> <PATH_TO_YOUR_HANDLERS_FILE> --foward-method <YOUR_DESIRED_METHOD>
``` 

## Debugging handlers using **cloudscript-engine**
You can attach your favorite debugger to **cloudscript-engine**'s process to debug your handlers.
Simply add the **--inspect** (or **-i**) option to enable Node.js inspector:

```bash
$ csengine run -t <YOUR_TITLE> <PATH_TO_YOUR_HANDLERS_FILE> --inspect
Debugger listening on ws://127.0.0.1:9229/...
```

A brief tutorials on how to debug your handlers running the engine:
* [JetBrains' WebStorm](https://github.com/StarbreezeStudios/cloudscript-engine/wiki/Debugging-handlers-using-JetBrains'-WebStorm)
* [Google Crome](https://github.com/StarbreezeStudios/cloudscript-engine/wiki/Debugging-handlers-using-Google-Chrome)

## Monitoring file changes
**cloudscript-engine** can watch changes on the source directory where you store your handlers so you only have to
save your files and relax. **cloudscript-engine** will reload and your new changes will be available for you.
Simply add the **--monitor** (or **-m**) option to enable file monitoring:

```bash
$ csengine run -t <YOUR_TITLE> <PATH_TO_YOUR_HANDLERS_FILE> --monitor
Monitoring changes on PATH_TO_YOUR_HANDLERS_FILE
```

## Scaffolding (since v0.0.11)
**cloudscript-engine** helps you creating a base project structure and new handlers with option.

### Initialize a new project
Use the `init` option to create a basic project structure within your project directory.
It will contain a sample HelloWorld handler, an index.js file exporting it and, optionally, a basic test.

```bash
$ csengine init
Creating base project structure...
creating handlers index
Base project structure created.
```

This will create a default init structure as follows:
```
.
+-- src
|   +-- index.js
|   +-- HelloWorld.js
+-- test
    +-- HelloWorld.js
```

### Creating additional handlers
Use the `create-handlers` option to create a basic handler you can start working with.
Also a test will be created.

```bash
$ csengine create_hander <HANDLER_NAME>
Creating handler MyHandler...
Handler MyHandler created. Don't forget to add it to your index.js fil
```

You may also specify a specific path for you handlers when providing the handler name
```bash
$ csengine create_hander handlers/MyHandler
```

### Scaffolding options:

* `--src-path` or `-s` Specifies where your handlers must be placed. by default it is `src` directory.
* `--test-path` or `-t` Specifies where your handlers' tests must be placed. by default it is 
`test` directory.
* `--no-tests` or `-n` Skip auto-generating tests for your new handlers.
* `--double-quotes` or `-d` By default, single quotes are used. With this option, you can change it 
to double quotes.
* `--force` or `-f` When creating new files, if any of them already exists, the process will stop. 
Using this option, you can force file creation.
