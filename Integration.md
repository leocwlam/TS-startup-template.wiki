# Integration

## Very simple
1. Just install another npm component to this project and start using the installed component.<br />
`$ npm i <PackageName> --save`
1. If the **Package** requires the **Type Definition**, then needs to install `@Type/<PackageName>` or you need to implement the Type Definition under your project.<br />
`$ npm i @Types/<PackageName> --save-dev`

## Example:
### Integrate with **[system-logger](https://github.com/leocwlam/system-logger)** ([npm](https://www.npmjs.com/package/system-logger))
* `$ npm i system-logger --save`<br />
* `$ npm i @types/system-logger--save-dev`<br />
* Create **LoggerConfig** class under **src/config/logger-config.ts**<br />
* Create **SampleLogger** class under **src/lib/logger/sample-logger.ts**<br />
* Add **DI Type** under **di.type.ts**<br />
`LoggerConfiguration: Symbol('LoggerConfiguration'),`<br />
* Modify **DI Config** under **di.config.ts**<br />
`import { LoggerConfig } from './config/logger-config';`<br />
`import { SampleLogger } from './lib/logger/sample-logger';`<br />
`container.bind<LoggerConfig>(Type.LoggerConfiguration).to(LoggerConfig);`<br />
`// container.bind<AppLogger>(Type.AppLogger).to(AppLogger);`<br />
`container.bind<SampleLogger>(Type.AppLogger).to(SampleLogger);`<br />
* Modify **server.ts**<br />
`import { SampleLogger } from './lib/logger/sample-logger';`<br />
`//const logger = container.get<AppLogger>(Type.AppLogger);`<br />
`const logger = container.get<SampleLogger>(Type.AppLogger);`<br />

### Setup the project as **SERVICE** **[system-service](https://github.com/leocwlam/system-service)** ([npm](https://www.npmjs.com/package/system-service))
