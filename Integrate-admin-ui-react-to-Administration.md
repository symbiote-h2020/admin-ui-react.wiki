# Prerequisites
* You need to install [npm](https://www.npmjs.com/get-npm)
* If you are working behind a corporate proxy you need to configure npm accordingly:
```
npm config set proxy http://proxy.company.com:8080
npm config set https-proxy http://proxy.company.com:8080
```
You might also need to specify the following:
```
npm config set strict-ssl false
npm config set registry http://registry.npmjs.org/
```
## Install dependencies
```
rm package-lock.json
npm install
```

## Compile and start the admin-ui-react in standalone mode
```
npm start
```
By doing so, you can also make sure that the code compiles correctly

## Creating an optimized production build
```
npm run build
```
The output can be found in the build directory

## Move the optimized build in the Administration component
 The optimized build needs to be placed in the _src/main/resources/static_ folder in the Administration component. You need to replace any existing files:
* Replace the following folders/files in the _src/main/resources/static_ with the newly created files from the build directory of the admin-ui-react:
  * static
  * asset-manifest.json
  * service-worker.js
  * favicon.ico
* Replace the _src/main/resources/templates/index.html_ with the newly created file from the build directory of the admin-ui-react
* Fix the indentation in the index.html file to avoid any problems with thymeleaf
* You have to replace all instances of _static/media_ in the _**whole Administration project**_ with _administration/static/media_. For example, this can be done in Intellij by using the shortcut _CTRL + SHIFT + R_
* Start the administration and go to http://localhost:8080/administration to make sure that the UI is presented correctly
  

