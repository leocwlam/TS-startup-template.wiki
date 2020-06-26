# Very simple
<b>1.</b>&nbsp;Create your custom project.
<details>
  <summary><strong>Click for detail</strong></summary>

`$ git clone https://github.com/leocwlam/TS-startup-template.git project`<br />
`$ cd project`<br />
`$ git remote set-url origin https://github.com/tester/project.git`<br />
`$ npx json -I -f package.json -e 'this.name="Project"'`<br />
`$ npx json -I -f package.json -e 'this.description="Project descripotion"'`<br />
`$ npx json -I -f package.json -e 'this.version="1.0.0"'`<br />
`$ npx json -I -f app-config.json -e 'this.name="Project"'`<br />
`$ npx json -I -f app-config.json -e 'this.description="Project descripotion"'`<br />
`$ npm install`<br />
</details>

<b>2.</b>&nbsp;Just install another npm component to this project and start using the installed component.
<details>
  <summary><strong>Click for detail</strong></summary>

`$ npm i <PackageName> --save`
</details>

<b>3.</b>&nbsp;If the **Package** requires the **Type Definition**, then needs to install `@Type/<PackageName>` or you need to implement the Type Definition under your project.
<details>
  <summary><strong>Click for detail</strong></summary>

`$ npm i @Types/<PackageName> --save-dev`
</details>


# Example:
## Integrate with **[**system-logger**](https://github.com/leocwlam/system-logger)** ([npm](https://www.npmjs.com/package/system-logger))
> _Create a simple application with external logging mechanism_
[**Download**](https://github.com/leocwlam/TS-startup-template/blob/master/docs/demos/IntegrationLoggerDemo.zip)
> <details>
>   <summary><strong>Click for detail</strong></summary>
> 
> * Create **[an empty integration-logger-demo](https://github.com/leocwlam/TS-startup-template#installation)** project from **TS-startup-template**<br />
> * `$ npm i system-logger --save`<br />
> * `$ npm i @types/system-logger--save-dev`<br />
> * Create **LoggerConfig** class under **src/config/logger-config.ts**<br />
> `import { injectable } from 'inversify';`<br />
> `import { level, LoggerConfiguration } from 'system-logger';`<br />
> `@injectable()`<br />
> `export class LoggerConfig implements LoggerConfiguration {`<br />
> &nbsp;&nbsp;`level: level = level.silly;`<br />
> &nbsp;&nbsp;`silent?: boolean | undefined = false;`<br />
> &nbsp;&nbsp;`externalDisplayFormat?: any = undefined;`<br />
> `}`<br />
> 
> * Create **SampleLogger** class under **src/lib/logger/sample-logger.ts**<br />
> `import { inject, injectable } from 'inversify';`<br />
> `import { Type } from '../../di.type';`<br />
> `import { LoggerConfiguration, Logger as SystemLogger } from 'system-logger';`<br />
> `import { Level } from './logger';`<br />
> `import { AppLogger } from './app-logger';`<br />
> `@injectable()`<br />
> `export class SampleLogger extends AppLogger {`<br />
> &nbsp;&nbsp;`private logger: SystemLogger;`<br />
> &nbsp;&nbsp;`public constructor(`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;`@inject(Type.LoggerConfiguration) loggerConfig: LoggerConfiguration) {`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`super();`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`this.logger = new SystemLogger(loggerConfig);`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;`}`<br />
> &nbsp;&nbsp;`private systemLogLevel(level: Level) {`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;`switch (level) {`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`case Level.error:`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 'error';`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`case Level.warn:`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 'warn';`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`case Level.info:`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 'info';`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`case Level.verbose:`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 'verbose';`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`case Level.debug:`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 'debug';`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`case Level.silly:`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 'silly';`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;`}`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 'info';`<br />
> &nbsp;&nbsp;`}`<br />
> &nbsp;&nbsp;`protected execute(level: Level, message: string, optional?: any): void {`<br />
> &nbsp;&nbsp;&nbsp;&nbsp;`this.logger.log(this.systemLogLevel(level), message, optional);`<br />
> &nbsp;&nbsp;`}`<br />
> `}`<br />
> 
> * Add **DI Type** under **di.type.ts**<br />
> `LoggerConfiguration: Symbol('LoggerConfiguration'),`<br />
> * Modify **DI Config** under **di.config.ts**<br />
> `import { LoggerConfig } from './config/logger-config';`<br />
> `import { SampleLogger } from './lib/logger/sample-logger';`<br />
> `container.bind<LoggerConfig>(Type.LoggerConfiguration).to(LoggerConfig);`<br />
> `// container.bind<AppLogger>(Type.AppLogger).to(AppLogger);`<br />
> `container.bind<SampleLogger>(Type.AppLogger).to(SampleLogger);`<br />
> * Modify **server.ts**<br />
> `import { SampleLogger } from './lib/logger/sample-logger';`<br />
> `//const logger = container.get<AppLogger>(Type.AppLogger);`<br />
> `const logger = container.get<SampleLogger>(Type.AppLogger);`<br />
> </details>

## Setup the project as **Service** **[**system-service**](https://github.com/leocwlam/system-service)** ([npm](https://www.npmjs.com/package/system-service))
> _Create a simple typescript service, which can be integrate with any external message system_
[**Download**](https://github.com/leocwlam/TS-startup-template/blob/master/docs/demos/IntegrationServiceDemo.zip)
> <details>
>   <summary><strong>Click for detail</strong></summary>
> 
> * Create **[an empty integration-service-demo](https://github.com/leocwlam/TS-startup-template#installation)** project from **TS-startup-template**<br />
> * `$ npm i system-service --save`<br />
> * `$ npm i @types/system-service --save-dev`<br />
> 
> * Create **ServiceConfig** class under **src/config/service-config.ts**<br />
> * Create **DemoConsumer** class with listen queue logic under **src/demo-consumer.ts**
> * Create **DemoService** class to monitor the service under **src/demo-service.ts**
> 
> * Add **DI Type** under **di.type.ts**<br />
> `MessageConsumer: Symbol('MessageConsumer'),`<br />
> `ServiceConfiguration: Symbol('ServiceConfiguration'),`<br />
> `SystemService: Symbol('SystemService'),`<br />
> 
> * Modify **DI Config** under **di.config.ts**<br />
> `import { DemoConsumer } from './demo-consumer';`<br />
> `import { DemoService } from './demo-service';`<br />
> `import { ServiceConfig } from './config/service-config';`<br />
> `import { SystemService, ServiceConfiguration, MessageConsumer} from 'system-service';`<br />
> `container.bind<MessageConsumer>(Type.MessageConsumer).to(DemoConsumer);`<br />
> `container.bind<ServiceConfiguration>(Type.ServiceConfiguration).to(ServiceConfig);`<br />
> `container.bind<SystemService>(Type.SystemService).to(DemoService);`<br />
> 
> * Modify **server.ts**<br />
> `import { SystemService } from 'system-service';`<br />
> `import { DemoService } from './demo-service';`<br />
> `const demoService: DemoService = container.get<SystemService>(Type.SystemService);`<br />
> `demoService.start();`<br />
> </details>


## Setup the project as **Web Service** with **[**express**](https://github.com/expressjs/express)** ([npm](https://www.npmjs.com/package/express)) and **swagger**
> _Create a simple **REST API Service** with **swagger** support_
[**Download**](https://github.com/leocwlam/TS-startup-template/blob/master/docs/demos/IntegrationWebServiceDemo.zip)
> ### **Swagger** ![Swagger Demo Image](https://github.com/leocwlam/TS-startup-template/blob/master/docs/images/WebServiceSwaggerDemo.png)
> **Note**: If you want to start up the service faster, you can stop to swagger code generate by setting up **"skipUpdateSwaggerJsonFile": true** under **swagger-config.json**.  Therefore, we need to setup **"skipUpdateSwaggerJsonFile": true** and copy the last swagger code generate **swagger.json** file during the deployment.
> <details>
>   <summary><strong>Click for detail</strong></summary>
> 
> * Create **[an empty integration-web-service-demo](https://github.com/leocwlam/TS-startup-template#installation)** project from **TS-startup-template**<br />
> * `$ npm i express --save`<br />
> * `$ npm i swagger-jsdoc --save`<br />
> * `$ npm i swagger-ui-express --save`<br />
> * `$ npm i @types/express --save-dev`<br />
> * `$ npm i @types/swagger-jsdoc --save-dev`<br />
> * `$ npm i @types/swagger-ui-express --save-dev`<br />
> 
> * Create **WebConfig** class under **src/config/web-config.ts**<br />
> * Setup **Web Service** system parameters under **web-config.josn**<br />
> * Create **SwaggerConfig** class under **src/config/swagger-config.ts**<br />
> * Setup **Swagger plug-in** system parameters under **swagger-config.josn**<br />
> 
> * Create **models** Folder
> * Create **Demo** model class with swagger definition under **src/models/demo.ts**<br />
> 
> * Create **controllers** Folder
> * Create **DemoController** class with swagger definition under **src/controllers/demo-controller.ts**<br />
> 
> * Create code swagger code generator logic under **src/swagger.ts**
> * Create simple code to start express and connect it with controller and swagger under **src/web-service.ts**
> 
> * Add **DI Type** under **di.type.ts**<br />
> `WebConfig: Symbol('WebConfig'),`<br />
> `SwaggerConfig: Symbol('SwaggerConfig'),`<br />
> `WebService: Symbol('WebService'),`<br />
> `DemoController: Symbol('DemoController'),`<br />
> 
> * Modify **DI Config** under **di.config.ts**<br />
> `import { WebConfig } from './config/web-config';`<br />
> `import { SwaggerConfig } from './config/swagger-config';`<br />
> `import { WebService } from './web-service';`<br />
> `import { DemoController } from './controllers/demo-controller';`<br />
> `container.bind<WebConfig>(Type.WebConfig).to(WebConfig);`<br />
> `container.bind<SwaggerConfig>(Type.SwaggerConfig).to(SwaggerConfig);`<br />
> `container.bind<WebService>(Type.WebService).to(WebService);`<br />
> `container.bind<DemoController>(Type.DemoController).to(DemoController);`<br />
> 
> * Modify **server.ts**<br />
> `import { WebService } from './web-service'`<br />
> `const webService: WebService = container.get<WebService>(Type.WebService);`<br />
> `webService.start();`
> </details>

## Other
### Setup the task application **[**system-task**](https://github.com/leocwlam/system-task)** ([npm](https://www.npmjs.com/package/system-task))
> _Create a simple task typescript application_
[**Download**](https://github.com/leocwlam/TS-startup-template/blob/master/docs/demos/IntegrationTaskDemo.zip)
> <details>
>   <summary><strong>Click for detail</strong></summary>
> 
> * Create **[an empty integration-task-demo](https://github.com/leocwlam/TS-startup-template#installation)** project from **TS-startup-template**<br />
> * `$ npm i system-task --save`<br />
> * `$ npm i @types/system-task --save-dev`<br />
> 
> * Modify the start logic to integrate with system-task under **server.ts**<br />
> </details>
