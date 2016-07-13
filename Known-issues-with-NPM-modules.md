# Known issues with 3rd party NPM dependencies

## Bugs / unexpected behavior (with workaround)
### phantomjs-prebuilt
 - PhantomJS (which runs our unit tests) has very poor support for ES5 modules. For example, `Array.find()` will fail.  
 workaround: include a polyfill in your `test/index.ts` entry file.

### typescript
 - Libraries that use the `export = ` syntax for exporting don't work in Typescript  
 workaround: add `"allowSyntheticDefaultImports": true` to your tsconfig.json and import your libary using the syntax `import * as name from 'some-npm-module'`

## Bugs / unexpected behavior (no workaround yet)
### (nothing here yet)

## Other tips/tricks
### (nothing here yet)