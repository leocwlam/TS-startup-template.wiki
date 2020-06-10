# Logging
## Simple Case
The application can start to log the message at console by default<br />
`import { AppConfig } from './config/app-config';`<br />
`const logger = container.get<AppLogger>(Type.AppLogger);`<br />
` `<br />
`logger.error('information message, {stace: '....'});`<br />
`logger.warn('Warn message, {});`<br />
`logger.log('information message);`<br />
`logger.verbose('Verbose message);`<br />
`logger.debug('Debug message);`<br />
`logger.silly('Silly message);`<br />

## Create the **custom Config**
* Create the new **custom config** class and implement **Config** interface
* Add the new **custom config** class for Dependency Injection (DI)
* Start to consume the new **custom config** as **Simple Case**<br />
_For Example_<br />
`import { Type } from './di.type';` // Setup StorageConfig DI under **src/di.type.ts**<br />
`import { StorageConfig } from './config/storage-config';` // **StorageConfig** is the new custom config class<br />
`const webConfig = container.get<StorageConfig>(Type.StorageConfig).config();`<br />

**Reference**<br />
* How to setup on [DI](https://github.com/leocwlam/TS-startup-template/wiki/DI)