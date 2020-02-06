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
Currently all application javascript is still plain ES5 syntax, so you can edit it freely and reload your page to see the changes.

* During development, run the watch command
```
npm run watch
```
This will launch a watch process that will watch every change being made to all `*.js` files and automatically lint it the changes with eslint. If your change is not compliant with the coding guidelines, it will output a warning or error immediately.

## Adapt application style
Currenlty there is 1 single application stylesheet (`autosubliminal.scss`) which is maintained in sass/scss.

* During development, run the watch command
```
npm run watch
```
This will launch a watch process that will watch every change being made to `autosubliminal.scss` and automatically 
compile it to `autosubliminal.css` in the correct location. You only need to (hard) reload you browser to see the changes or run with your browser development tools window open with caching disabled.

* After code completion, run the gulp build command to include everything in the application files
```
npm run build
```
