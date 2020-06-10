# Configuration
## Simple Case
### Add any new configuration values under **_src/app-config.json_** for app
The application can get the values as
`import { Type } from './di.type';`<br \>
`import { AppLogger } from './lib/logger/app-logger';`<br \>
`const appConfig = container.get<AppConfig>(Type.AppConfig).config();`<br \>

