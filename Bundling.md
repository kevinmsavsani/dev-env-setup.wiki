# Module formats
> IIFE, AMD, UMD, CommonJS, ES

# Why use ES6 modules?
* standardized 
* statically analyzable
> Improved autocomplete, intelligent refactoring, fails fast, tree shaking(dead code elimination)
* Easy to read
> named imports, default exports

# Popular bundlers
1. RequireJS
2. Browserify(simple)
> first bundler to reach mass adoption, bundle npm packages for web, large plugin ecosystem
3. webpack(comprehensive)
> Bundles more than just JS, Import CSS,images,etc like JS, Built in hot-reloading web server
4. rollup(performant libraries)
> good at tree shaking, faster loading production code, great for library authors
5. parcel(no config)
> logical defaults, get started quickly, code splitting, asset bundling, faster than webpack
6. snowpack(instant front-end builds)
> near instant startup, instant refresh on save, build once,cache forever, builtin support for TS,React,CSS,etc, Plugin ecosystem

# Why webpack
1. much more than JS
> CSS, Images, Fonts, HTML
2. Bundle splitting
3. Hot module reloading

# Sourcemaps

 To debug bundled code
* Maps code back to original source
* part of our build
* downloaded if you open developer tools
