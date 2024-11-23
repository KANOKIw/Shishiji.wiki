# Inheriting
After cloning and building the repository, please read this.

## Prerequisites

You'll need the following tools:

* [Git](https://git-scm.com)
* [Node.JS](https://nodejs.org/en/download/prebuilt-binaries), version `>=18.x`
  - You'll be downloading a lot of packages wia `npm`
* [Visual Studio Code](https://code.visualstudio.com/), because I love it.
* A C/C++ compiler (if you edit the codes)

## Building

Install and build all of the dependencies using npm:
```
cd Shishiji
npm install
```
After confirming that `npx` is installed, you will be able to run the server for the web application.
```
.\scripts\server\Server.bat
```
This runs both of main web app server and the server for searching exhibition groups. You can just got `localhost` and see the result.

## Editing

You can see main codes at `/src/`. The folder `server` literally contains the server source codes, and the folder `assets` contains the scripts of client-side Diverge (mainly written in javascript). After you editting the scripts in `assets`, you have to run a apparent compiler script that combines all of the scripts for client-side Diverge. Run `/scripts/BuildApp.cpp` by your own C/C++ compiler. Then combined and minified ones go to `/src/assets/builds` (this doesn't have to be mentioned). Also the codes of the article editor at `/src/assets/editor`'d be combined by the C++ script. The server scripts are mainly at `/src/server/handler` and they are mysteriously made of classes by no means. I apologize for coding like that.