## Summary
* Node.js doesn’t understand TS/Webpack aliases by default.
* For TypeScript, use tsconfig-paths.
* For CommonJS, use module-alias.
* For ESM, use "imports" in package.json.
* Aliases must start with # in "imports" for Node.js native support.
* You must include the file extension (.js, .mjs, .ts) in imports.
* Works in production without any build step.
* If you want TypeScript + ESM, you can still use "imports" in package.json and set "module": "ESNext" in tsconfig.json.

## Important
### To write and compile a program in ECMAScript, set the type to module.
**[NOTE]** In ESM mode ("type": "module" in package.json), you can’t use --require like in CommonJS.
> **package.json**
> ```
> {
>   "name": "sample",
>   "version": "1.0.0",
>   "description": "",
>   "main": "index.js",
>   "scripts": {
>     "build": "tsc -p tsconfig.paths.json && tsc-alias -p tsconfig.paths.json",
>     "start": "node --enable-source-maps dist/index.js",
>     "dev": "node --trace-deprecation --import ./ts-node-register.ts src/index.ts"
>   },
>   "keywords": [],
>   "author": "",
>   "license": "ISC",
>   "type": "module",
>   "devDependencies": {
>     "@types/node": "^25.0.10",
>     "ts-node": "^10.9.2",
>     "tsc-alias": "^1.8.16",
>     "tsconfig-paths": "^4.2.0",
>     "typescript": "^5.9.3"
>   }
> }
> ```

### In TypeScript, to write ts-node in ECMAScript, set module and moduleResolution to NodeNext.
> **tsconfig.json**
> ```
> {
>   "compilerOptions": {
>     "target": "ESNext",
>     "module": "NodeNext",
>     "moduleResolution": "NodeNext",    
>     "esModuleInterop": true,
>     "forceConsistentCasingInFileNames": true,
>     "strict": true,
>     "skipLibCheck": true
>   }
> }
> ```

### Configure ts-node to compile and debug TypeScript, and use aliases for the relative project path.
> tsconfig.paths.json
> ```
> {
>   "extends": "./tsconfig.json",
>   "ts-node": {
>     "esm": true,
>     "experimentalSpecifierResolution": "node",
>     "require": ["tsconfig-paths/register"],
>     "transpileOnly": true,
>     "files": true,
>     "compilerOptions": {
>       "module": "NodeNext"
>     }
>   },
>   "compilerOptions": {
>     // "rootDir": "./src",
>     "baseUrl": "./src",
>     "paths": {
>       "@utils/*": ["utils/*"],
>       "@models/*": ["models/*"],
>       "@controllers/*": ["controllers/*"],
>       "@middlewares/*": ["middlewares/*"],
>       "@services/*": ["services/*"],
>       "@config/*": ["config/*"],
>       "@routes/*": ["routes/*"],
>       "@views/*": ["views/*"],
>       "@interfaces/*": ["interfaces/*"],
>       "@helpers/*": ["helpers/*"],
>       "@types/*": ["types/*"],
>       "@validators/*": ["validators/*"],
>       "@constants/*": ["constants/*"],
>       "@database/*": ["database/*"],
>       "@tests/*": ["tests/*"]
>     },
>     "outDir": "./dist"
>   },
>   "include": ["src/**/*"],
>   "exclude": ["node_modules", "dist"]
> }
> ```

### Set ts-node flags and options programmatically, without using the CLI.
> ts-node-register.ts
> ```
> import { register } from 'node:module';
> import { pathToFileURL } from 'node:url';
>
> register('ts-node/esm', pathToFileURL('./'));
> ```