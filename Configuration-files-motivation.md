On this page you can find a detailed explanation for the motivation behind each configuration file.

# Overview
 - **tsconfig.json** the [typescript](https://www.typescriptlang.org/) configuration that will be used in npm/system/es6 builds
 - **typings.json** the [typescript](https://www.typescriptlang.org/) definitions that are required to compile the default seng-boilerplate setup
 - **tslint.json** configuration for the [typescript linter](https://palantir.github.io/tslint/)
 - **travis.yml** configuration for [travis-ci](https://travis-ci.org/)
 - **karma.conf.js** configuration for [karma](https://karma-runner.github.io/) that will be used for unit testing and calculating code coverage.
 - **config/webpack.config.js** configuration for [webpack](https://webpack.github.io/) when building for umd/amd/commonjs2/browser
 - **config/webpack.config.test.js** configuration for when [webpack](https://webpack.github.io/) is running as a preprocessor inside [karma](https://karma-runner.github.io/) for unit testing
 - **config/tsconfig.webpack.json** alternative [typescript](https://www.typescriptlang.org/) configuration that will be used when building umd/amd/commonjs2/browser using [webpack](https://webpack.github.io/)
 - **config/tsconfig.test.json** alternative [typescript](https://www.typescriptlang.org/) configuration that will be used when compiling through [webpack](https://webpack.github.io/) and [karma](https://karma-runner.github.io/) when running unit tests
