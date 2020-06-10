# Logging
## Simple Case
The application can start to log the message at console by default<br />
`import { Type } from './di.type';`<br />
`import { AppLogger } from './lib/logger/app-logger';`<br />
`const logger = container.get<AppLogger>(Type.AppLogger);`<br />
` `<br />
`logger.error('information message', {cid: 'cf16dbb2-e7e5-42a8-9508-e2d7619d4905'}, trace: 'server.js/....'});`<br />
`logger.warn('Warn message', {cid: 'cf16dbb2-e7e5-42a8-9508-e2d7619d4905'});`<br />
`logger.log('information message');`<br />
`logger.verbose('Verbose message');`<br />
`logger.debug('Debug message', {cid: 'cf16dbb2-e7e5-42a8-9508-e2d7619d4905'});`<br />
`logger.silly('Silly message');`<br />

## **Create**/**Injection** new logger with the existing **Logger** framework
### Injection the new logging way and continue using **AppLogger** class
* **Option 1)**: Overwritten the logging method under **src/di.config.ts**<br />
`container.bind(Type.ExternalLogger).toFunction(console.log);` // replace '**console.log**' with the custom logging method
* **Option 2)**: Create the new logger class Inherit **AppLogger** class
1. Create new logger class Inherit **AppLogger** class
1. Remap the container binding<br />
**Remove** `container.bind<AppLogger>(Type.AppLogger).to(AppLogger);` // under '**./src/di.config.ts**'<br />
**Add** `container.bind<CustomLogger >(Type.AppLogger).to(CustomLogger);` // under '**./src/di.config.ts**'<br />
`const logger = container.get<CustomLogger >(Type.AppLogger);` // under '**./src/server.ts**'<br />


### Create the **custom Logger**
* Create the new **custom Logger** class and implement **Logger** interface
* Add the new **custom Logger** class for Dependency Injection (DI)
* Start to consume the new **custom Logger** as **Simple Case**<br />
_For Example_<br />
`import { Type } from './di.type';` // Setup StorageConfig DI under '**src/di.type.ts**'<br />
`import { CustomLogger } from './lib/logger/custom-logger';`<br />
`const logger = container.get<CustomLogger >(Type.CustomLogger);` // under '**./src/server.ts**'<br />


### Integration with the other logging framework
[Integrate with system-logger](https://github.com/leocwlam/TS-startup-template/wiki/Integration#integrate-with-system-logger-npm)

**Reference**<br />
* How to setup on [DI](https://github.com/leocwlam/TS-startup-template/wiki/DI)