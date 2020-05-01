If you decide to make some changes to the frontend, there are a few tools available to make your life easier.
Packaging of frontend files (javascript, css, images, ...) is done via Gulp.

## Install nodejs/npm

Nodejs version >= 10.12.0

## Enable development mode
Enable development mode before you start with development.
If you enable it, all javascript and css files will be available in non-minified format, which will make it easier to debug.
To enable development mode, see [here](https://github.com/h3llrais3r/Auto-Subliminal/wiki/Developer-mode).

## New Javascript dependency
* Install development package through npm
```
npm install --save-dev --save-exact <package>
```

* Install runtime package through npm
```
npm install --save --save-exact <package>
```

* Adapt `gulpfile.js` to include the required javascript, css, images, ...

* Run the gulp build command to include everything in the vendor files
```
npm run build
```

## Adapt application javascript
All javascript files are maintained in the `web/src/js` folder and are transpiled with babel to ES5 in the `web/static/js` folder. This to support as much as browsers as possible.

* During development, run the watch command
```
npm run watch
```
This will launch a watch process that will watch every change being made to all `*.js` files. It automatically lints and transpiles the files to the correct location. If your change is not compliant with the coding guidelines, it will output a warning or error immediately. You only need to (hard) reload you browser to see the changes or run with your browser development tools window open with caching disabled.

## Adapt application style
All application stylesheets (currently only `autosubliminal.scss`) are maintained in the `web/src/scss` folder and are compiled with sass to css in the `web/static/css` folder.

* During development, run the watch command
```
npm run watch
```
This will launch a watch process that will watch every change being made to all `*.scss` files. It automatically lints and
compiles the files to the correct location. If your change is not compliant with the coding guidelines, it will output a warning or error immediately. You only need to (hard) reload you browser to see the changes or run with your browser development tools window open with caching disabled.

## Code completion
After code completion, run the gulp build command to include everything in the application files
```
npm run build
```
