## Introduction
Protractor is an E2E UI automation testing tool for angular or Angular JS and it is very similar to selenium webdriver. Angular is having some extra web element like ng-model, ng-if so we can’t test angular application without protractor. Protractor is built on the  top of WebDriverJS that is using native events and browser-specific drivers which interacting with web application.

Before jumping into protractor some background which we should know. As all of us know the angularJS is developed using javascript. In simple word we need to know javascript for angularJS application development. Angular is advanced version of AngularJS. Development of any application in Angular we are using TypeScript. So if we need to write test case in protractor we can use javascript or typescript. 

## Environment Setup
One more information before we start the setup. We need to know about npm or node platform manager which is very important platform on which we can install the protractor. NPM is the platform which is mandatory to exist on your machine to get protractor work on your machine. The simplest way to know whether the node or npm is available or not go to the command prompt or terminal type command npm -v or node -v        
If  node or npm is not available then please visit node.org and download the latest version and install. 
After installation of npm or node you can install protractor

Command to install protractor from command line or terminal:
`npm install -g protractor`

Command to add/update webdriver
`webdriver-manager update`

Now start up a server with:
`webdriver-manager start`

## Application setup and development environment - 
There are N number of IDE’s are available like sublime text, visual studio code, eclipse or netbeans etc. These all are open source tools. Also there are some paid IDE available. 

There are two programming language options we can use for development. 
Javascript 
Typescript

In this document all samples developed using typescript. As typescript is more easy and simple. 
If anyone is not much aware of typescript then please visit [typescript](https://www.typescriptlang.org/)

Typescript is very similar to javascript.   
Use `npm install -g @angular/cli` for installing angular-cli. Basically angular-cli setup the development environment for angular 2 and also having provision for protractor as well. After successfully angular cli get installed one can use ng commands from command prompt or terminal.
Try `ng --help` to get help.

Follow the steps to create new application :
1. Open terminal or command prompt
1. Use `ng new simple-test-app`
1. If you see the folder structure in application folder

Now we can go with required files and folder one by one.
1. package.json - 
1. protractor.config.js
1. e2e folder

### Package.json
package.json file is having few commands, few dependencies. So we need to know  `"e2e": "protractor"`
If we need to run protractor then go to terminal and use `npm run e2e`.
This command will execute your protractor test cases.

### Protractor.config.js

In this file you can set baseurl, browser, file-naming structure, testing framework. The default framework used by protractor is jasmine. One can change to mocha or any other framework.

### Folder e2e 

### App.e2e-spec.ts
Here need to add application specific the test cases 

### App.po.ts
Page object related data need to specify here.

These are very important file in automation point.
Rest of the files and folders are used for developing the angular application and In node_module all dependencies are stored.
One can change baseurl, as per application you can write the page object and write the tase cases and run the application ng run e2e.

For advanced knowledge visit [protractor](protractortest.org)

Happy coding :)        

Stay connected for more stuff. 

