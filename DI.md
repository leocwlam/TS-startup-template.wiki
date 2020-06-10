## Dependency Injection
_There are 2 steps to setup the DI_<br />
### Setup the Type
Under **./src/di.type.ts** add or modify the **Type** reference<br />
_For example_:<br />
`export const Type = {`<br />
&nbsp;&nbsp;`AppConfig: Symbol('AppConfig'),`<br />
&nbsp;&nbsp;`AppLogger: Symbol('AppLogger'),`<br />
&nbsp;&nbsp;`ExternalLogger: Symbol('ExternalLogger'),`<br />
`};`<br />

### Setup the container
Under **./src/di.config.ts** add or modify the class, method or constant or another factory<br />
_For example_:<br />
`container.bind<AppLogger>(Type.AppLogger).to(AppLogger);`