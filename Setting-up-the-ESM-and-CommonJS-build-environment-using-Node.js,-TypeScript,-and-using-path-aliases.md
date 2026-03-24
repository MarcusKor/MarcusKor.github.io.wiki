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
* To write and compile a program in ECMAScript, set the type to module.
* Node.js + TypeScript + ESM + path aliases 
* In ESM mode ("type": "module" in package.json), you can’t use --require like in CommonJS.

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
>     "clear": "rimraf node_modules dist",
>     "init": "npm install && npm run build && npm run start",
>     "build:cjs": "npm pkg set type=\"commonjs\" && tsc -p tsconfig.cjs.json && tsc-alias -p tsconfig.cjs.json",
>     "build:esm": "npm pkg set type=\"module\" && tsc -p tsconfig.esm.json && tsc-alias -p tsconfig.esm.json",
>     "build": "npm run build:cjs && npm run build:esm",
>     "dev": "tsx watch --import ./alias-loader.mjs src/index.ts",
>     "start:cjs": "npm pkg set type=\"commonjs\" && tsx --import ./alias-loader.mjs src/index.js",
>     "start:esm": "npm pkg set type=\"module\" && tsx --import ./alias-loader.mjs src/index.js",
>     "start": "npm run start:cjs && npm run start:esm",
>     "serve:cjs": "npm pkg set type=\"commonjs\" && node dist/cjs/index.js",
>     "serve:esm": "npm pkg set type=\"module\" && node dist/esm/index.js",
>     "serve": "npm run serve:cjs && npm run serve:esm"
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
>       "@/*": ["*"]
>     }
>   },
>   "include": ["src/**/*"],
>   "exclude": ["node_modules", "dist"]
> }
> ```

> **tsconfig.esm.json**
> ```
> {
>   "extends": "./tsconfig.json",
>   "compilerOptions": {
>     "module": "NodeNext",
>     "moduleResolution": "NodeNext",
>     "outDir": "./dist/esm",
>     "verbatimModuleSyntax": true
>   }
> }
> ```

> **tsconfig.cjs.json**
> ```
> {
>   "extends": "./tsconfig.json",
>   "compilerOptions": {
>     "module": "ESNext",
>     "outDir": "./dist/cjs",
>     "verbatimModuleSyntax": false
>   }
> }
> ```

> **[NOTE]**
> * In ESM, you must include .js in the import path, even in TypeScript.
> * TypeScript will resolve it correctly during compilation.
> **src/services/userService.ts**
> ```
> import { log } from '@/utils/logger.js';
> export function getUser(id: number) {
>   log(`Fetching user with id: ${id}`);
>   return { id, name: 'John Doe' };
> }
>```
> **src/utils/logger.ts**
> ```
> export function log(message: string) {
>   console.log(`[LOG] ${message}`);
> }
> ```
> **src/index.ts**
> ```
> import { getUser } from '@/services/userService.js';
> console.log(getUser(1));
> ```

