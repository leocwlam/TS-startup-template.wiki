# Welcome to the TS-startup-template


***
> Provide the basic TypeScript startup framework to help initial any project implementation. It can be easy to inject any logging mechanism and integrate with any service framework.

[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/leocwlam/system-task/blob/master/LICENSE)
[![Build Status](https://travis-ci.org/leocwlam/TS-startup-template.svg?branch=master)](https://travis-ci.org/leocwlam/TS-startup-template)
[![Coverage Status](https://coveralls.io/repos/github/leocwlam/TS-startup-template/badge.svg?branch=master)](https://coveralls.io/github/leocwlam/TS-startup-template?branch=master)
[![Dependency Status](https://david-dm.org/leocwlam/TS-startup-template.svg)](https://david-dm.org/leocwlam/TS-startup-template)
[![devDependency Status](https://david-dm.org/leocwlam/TS-startup-template/dev-status.svg)](https://david-dm.org/leocwlam/TS-startup-template?type=dev)
[![semantic-release](https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--release-e10079.svg)](https://github.com/semantic-release/semantic-release)
[![Known Vulnerabilities](https://snyk.io/test/github/leocwlam/TS-startup-template/badge.svg)](https://snyk.io/test/github/leocwlam/TS-startup-template)
[![start with why](https://img.shields.io/badge/start%20with-why%3F-brightgreen.svg?style=flat)](https://github.com/leocwlam/TS-startup-template/wiki)


***
## Use Cases
* TS-startup-template helps to start up your own new typescript project, which can be service/application.
* TS-startup-template supports the following key features:
> Simple configuration build in for your app<br />
> Simple logging build in for your app<br />
> Unit Test framework build in to help you testing your code<br />
> Easy to format the typescript code to standard<br />
> Easy to build the typescript code<br />
> Prepare code for deployment<br />

***
## Create your new custom project from TS-startup-template
`$ git clone https://github.com/leocwlam/TS-startup-template.git NewProject`<br />
`$ cd NewProject                                                           `<br />
`$ git remote set-url origin https://github.com/tester/newproject.git`<br />
`$ npx json -I -f package.json -e 'this.name="NewProject"'`<br />
`$ npx json -I -f package.json -e 'this.description="New Project descripotion"'`<br />
`$ npx json -I -f package.json -e 'this.version="1.0.0"'`<br />
`$ npx json -I -f app-config.json -e 'this.name="New Project"'`<br />
`$ npx json -I -f app-config.json -e 'this.description="New Project descripotion"'`<br />
`$ npm install                                                          `<br />

## Start your new custom project implementation
* Modify the code under **src/server.ts**; add new files under **src** folder for your great idea.
* Build your project at dev mode
`$ npm run start:dev`<br />
or 
* Test your custom project continue
`$ npm run test:dev`<br />

***
## Deploy your custom project
* Build project<br />
`$ npm run build`<br />

* Deploy the following folders and files after the build process<br />
`dist folder`<br />
`node_modules folder`<br />
`package.json`<br />
`app-config.json`<br />

***
## Project related sessions
* [CLI Command](https://github.com/leocwlam/TS-startup-template/wiki/CLI-Command)
* [Configuration](https://github.com/leocwlam/TS-startup-template/wiki/Configuration)
* [DI](https://github.com/leocwlam/TS-startup-template/wiki/DI-(Dependency-Injection))
* [Integration](https://github.com/leocwlam/TS-startup-template/wiki/Integration)
* [Logging](https://github.com/leocwlam/TS-startup-template/wiki/Logging)
* [License](https://github.com/leocwlam/TS-startup-template/wiki/License)
***
