Using the Rust language, develop operating system and platform-independent system program libraries and apps so that they can be used in various development languages.

### 1. Install nodejs
```
At Windows:
Press Windows key + X -> select Windows PowerShell (Admin) or Terminal (Admin)

C:\> winget search OpenJS.NodeJS
C:\> winget install -e --id OpenJS.NodeJS.LTS (or OpenJS.NodeJS)

At Linux:
$ sudo apt update
$ sudo apt install nodejs npm
```
### 2. Install napi-rs using npm.
```
npm install -g @napi-rs/cli
```

### 3. Install just using cargo.
```
cargo install just
```



