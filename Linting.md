# Why Lint
1. Enforce Consistency 
> curly brace position, alert/ confirm, trailing commas, globals, eval
2. Avoid mistakes
> Extra Parenthesis, Overwriting function, Assignment in conditional, missing default case in switch, debugger/console.log

# Linters
1. JSLint
2. JSHint
3. ESLint

# ESLint configurations
1. Config format

> a. Dedicated config file
> > not tied to npm

> b. package.json
> > one less file

2. Which built-in rules
> it have many rules we can select from

3. Warning or errors
> warning - can continue development, can be ignored, team must agree: fix warnings
> error - breaks the build, cannot be ignored, team is forced to comply

4. Which plugins
> eg. eslint-plugin-react

5. Use preset instead
> recommended, use preset and tweak few as per requirement
> airbnb, standard JS

# Watch file with ESLint
1. eslint-loader 
> Re-lints all files upon save
2. eslint-watch
> ESLint wrapper that adds file watch, not tied to webpack, better warning/error formatting, displays clean message, easily linmts tests and build scripts too

# ESLint may not support experimental javascript features
> can use babel-eslint for experimental javascript features

# Why Lint via an automated build process
1. One place to check
2. Universal configuration
3. Part of continuous integration






