## Summary
* Node.js doesn’t understand TS/Webpack aliases by default.
* For TypeScript, use tsconfig-paths.
* For CommonJS, use module-alias.
* For ESM, use "imports" in package.json.
* Aliases must start with # in "imports" for Node.js native support.
* You must include the file extension (.js, .mjs, .ts) in imports.
* Works in production without any build step.
* If you want TypeScript + ESM, you can still use "imports" in package.json and set "module": "NodeNext" in tsconfig.json.

**[INFORMATION]**
* Node.js + TypeScript + ESM + path aliases 

## Why this works
* "module": "ESNext" and "moduleResolution": "NodeNext" -> ensures TS compiles to ESM-compatible code.
* "paths" matches "imports" in package.json for editor IntelliSense.

## Important
### To write and compile a program in ECMAScript, set the type to module.
**[NOTE]**
* In ESM mode ("type": "module" in package.json), you can’t use --require like in CommonJS.
* In Node.js, we use ESM imports, so we set up a path alias.
> **package.json**
> ```
> {
>   "name": "auth-svr",
>   "version": "1.0.0",
>   "description": "Authentication server",
>   "type": "module",
>   "main": "./dist/cjs/index.js",
>   "module": "./dist/esm/index.js",
>   "types": "./dist/esm/index.d.ts",
>   "exports": {
>     ".": {
>       "require": "./dist/cjs/index.js",
>       "import": "./dist/esm/index.js"
>     }
>   },
>   "scripts": {
>     "init": "npm install && npm run build && npm run start",
>     "clear": "rimraf dist node_modules",
>     "dev": "tsx ./src",
>     "dev:watch": "nodemon --exec \"tsx ./src\"",
>     "build:cjs": "tsc -p tsconfig.cjs.json",
>     "build:esm": "tsc -p tsconfig.esm.json",
>     "build": "npm run build:cjs && npm run build:esm",
>     "postbuild": "tsc-alias -p tsconfig.cjs.json && tsc-alias -p tsconfig.esm.json",
>     "deploy": "node scripts/copy-extra.ts",
>     "start:cjs": "node --enable-source-maps dist/cjs/index.js",
>     "start:esm": "node --enable-source-maps dist/esm/index.js",
>     "start": "npm run start:cjs && npm run start:esm"
>   },
>   "keywords": [],
>   "author": "IL HWAN JEONG (Marcus)",
>   "license": "VS3CODEFACTORY License",
>   "devDependencies": {
>     "@types/node": "^25.0.10",
>     "nodemon": "^3.1.11",
>     "rimraf": "^6.1.2",
>     "tsc-alias": "^1.8.16",
>     "tsconfig-paths": "^4.2.0",
>     "tsx": "^4.21.0",
>     "typescript": "^5.9.3"
>   }
> }
> ```

### In TypeScript, set module and moduleResolution to NodeNext and specify a path alias.
> **tsconfig.json**
> ```
> {
>   // Visit https://aka.ms/tsconfig to read more about this file
>   "compilerOptions": {
>     // Environment Settings
>     // See also https://aka.ms/tsconfig/module
>     "target": "ESNext",
>
>     // Other Outputs
>     "sourceMap": true,
>     "declaration": true,
>     "declarationMap": true,
>
>     // Stricter Typechecking Options
>     "noUncheckedIndexedAccess": true,
>     "exactOptionalPropertyTypes": true,
>
>     // Style Options
>     "noImplicitReturns": true,
>     "noImplicitOverride": true,
>     "noUnusedLocals": true,
>     "noUnusedParameters": true,
>     "noFallthroughCasesInSwitch": true,
>     "noPropertyAccessFromIndexSignature": true,
>
>     // Recommended Options
>     "strict": true,
>     "jsx": "react-jsx",
>     "verbatimModuleSyntax": true,
>     "isolatedModules": true,
>     "noUncheckedSideEffectImports": true,
>     "moduleDetection": "force",
>     "skipLibCheck": true,
>     "forceConsistentCasingInFileNames": true,
>     "esModuleInterop": true,
>
>     // File Layout
>     "baseUrl": "./src",
>     "paths": {
>       "@utils/*": ["utils/*"],
>       "@services/*": ["services/*"]
>     }
>   },
>   "include": ["src/**/*"],
>   "exclude": ["node_modules", "dist"]
> }
> ```

### Settings for compiling ESM style script code.
> tsconfig.esm.json
> ```
> {
>   "extends": "./tsconfig.json",
>   "compilerOptions": {
>     "module": "NodeNext",
>     "moduleResolution": "NodeNext",
>     "outDir": "./dist/esm"
>   }
> }
> ```

### Settings for compiling CommonJS style script code.
> tsconfig.cjs.json
> ```
> {
>   "extends": "./tsconfig.json",
>   "compilerOptions": {
>     "module": "ESNext",
>     "outDir": "./dist/cjs"
>   }
> }
> ```

### Import relative path module with path alias in TypeScript
**[NOTE]**
* In ESM, you must include .js in the import path, even in TypeScript.
* TypeScript will resolve it correctly during compilation.
> src/services/userService.ts
> ```
> import { log } from '@utils/logger.js';
> export function getUser(id: number) {
>   log(`Fetching user with id: ${id}`);
>   return { id, name: 'John Doe' };
> }
>```
> src/utils/logger.ts
> ```
> export function log(message: string) {
>   console.log(`[LOG] ${message}`);
> }
> ```
> src/index.ts
> ```
> import { getUser } from '@services/userService.js';
> console.log(getUser(1));
> ```

