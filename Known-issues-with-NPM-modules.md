## Bugs / unexpected behavior (with workaround)
### phantomjs-prebuilt
 - PhantomJS (which runs our unit tests) has very poor support for ES5. For example, `Array.find()` will fail.  
 workaround: include a polyfill in your `test/index.ts` entry file.

### typescript
 - Libraries that use the `export = ` syntax for exporting don't work in Typescript  
 workaround: add `"allowSyntheticDefaultImports": true` to your tsconfig.json and import your libary using the syntax `import * as name from 'some-npm-module'`
 - The `awesome-typescript-loader` used in webpack builds and tests cannot correctly handle the `const enum` inlining, so the `"preserveConstEnums"` should be set to `true`. We want to have them preserved anyways so consumers of the modules can import and use those enums.

### sinon
Sinon is not in our boilerplate by default but we will often include it for detecting function calls in unit tests.
 - Sinon does not work well with webpack  
 workaround: use the sinon 2.0.0 prerelease

## Bugs / unexpected behavior (no workaround yet)
### karma-remap-istanbul
 -  karma-remap-istanbul (for source mapping in our test coverage report) fails on the first run with the following message:  
 `WARN [reporter.remap-istanbul]: Could not find any specified files, exiting without doing anything.`  
 When the output files are already there the error will disappear on the second run.  
 See: https://github.com/marcules/karma-remap-istanbul/issues/3

## Other tips/tricks
### (nothing here yet)