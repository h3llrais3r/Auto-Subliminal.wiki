If you decide to make some changes to the frontend, there are a few tools available to make your life easier.
Packaging of frontend files (javascript, css, images, ...) is done via Gulp.

### New Javascript dependency
* Install runtime package through npm
```
npm install --save --save-exact <package>
```

* Install development package through npm
```
npm install --save-dev --save-exact <package>
```

* Adapt `gulpfile.js` to include the required javascript, css, images, ...

* Run the gulp build command to include everything in the vendor files
```
npm run build
```