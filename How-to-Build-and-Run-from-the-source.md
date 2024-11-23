### Inheriting

After cloning and building the repository, please read this.

## Prerequisites

You'll need the following tools:

* [Git](https://git-scm.com)
* [Node.js](https://nodejs.org/en/download/prebuilt-binaries), version `>=18.x`
  - You'll be downloading a lot of packages via `npm`.
* [Visual Studio Code](https://code.visualstudio.com/), because I love it.
* A C/C++ compiler (if you edit the code).

## Building

Install and build all the dependencies using npm:
```
cd Shishiji
npm install
```
After confirming that `npx` is installed, you can run the server for the web application.
```
.\scripts\server\Server.bat
```
This will run both the main web app server and the server for searching exhibition groups. You can simply visit `localhost` to see the result.

## Editing

The main code is located in the `/src/` folder. The `server` folder contains the server source code, and the `assets` folder contains the client-side Diverge scripts (mainly written in JavaScript). After editing the scripts in the `assets` folder, you need to run a compiler script that combines all the client-side Diverge scripts. Run `/scripts/BuildApp.cpp` with your C/C++ compiler. The combined and minified files will be placed in `/src/assets/builds` (this doesn't need to be mentioned). The code for the article editor is located in `/src/assets/editor` and will also be combined by the C++ script. The server scripts are mainly in `/src/server/handler` and are mysteriously written using classes (I apologize for the coding style).
