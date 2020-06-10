# Configuration
## Simple Case
### Add any new configuration values under **_src/app-config.json_** for app
The application can get the values as<br />
`import { Type } from './di.type';`<br />
`import { AppConfig } from './config/app-config';`<br />
`const appConfig = container.get<AppConfig>(Type.AppConfig).config();`<br />
` `<br />
`// appConfig.name gets the `**name**` value from `**_src/app-config.json_**<br />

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