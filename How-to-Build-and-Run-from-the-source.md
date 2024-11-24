# Inheriting

Upon successfully cloning and building the repository, please ensure that you read the following instructions.

## Prerequisites

The following tools are required:

* [Git](https://git-scm.com)
* [Node.js](https://nodejs.org/en/download/prebuilt-binaries), version `>=18.x`
  - You will be required to download a considerable number of packages via `npm`.
* [Visual Studio Code](https://code.visualstudio.com/), as it is my preferred editor.
* A C/C++ compiler (if you intend to modify the code).

## Building

To install and build all necessary dependencies, please use the following command:
```
cd Shishiji
npm install
```
(You may notice from the directory `/extensions/npmr`, which was made to set up the development environment on different devices, that `npmr` essentially performs the same task as this command. It was the so-called reinvention of the wheel!!)a
Once you have confirmed that `npx` is installed, you may proceed to run the server for the web application by executing:
```
.\scripts\server\Server.bat
```
This will launch both the primary web application server and the server responsible for searching exhibition groups. You may simply access the application by visiting `localhost`.

## Editing

The core application code resides within the directory `/src`. The  directory `/src/server` contains the server-side source code, while the directory `/src/assets` houses the client-side scripts of [Diverge](https://shishijifes.com) (primarily written in JavaScript). 

### Ofos

Ofos is a specialized extension developed for JavaScript to ensure that all types are recognized before any operations, preventing potential issues. It operates in a primitive manner by setting all files containing necessary types for development into an editable state upon the launch of VSCode, enabling their recognition. To activate this extension, build the project located under `/extensions/ofos` to generate the corresponding `.vsix` file, which can then be installed. Alternatively, it can be downloaded from [here](https://marketplace.visualstudio.com/items?itemName=kanokiw.ofos-kanokiw). For configuration, the `/.vscode/ofos.json` file included in this repository is sufficient and requires no additional modifications. Once downloaded, it becomes easier to edit.

After making modifications to the scripts within the directory `/src/assets`, you must execute a compilation script that combines all the client-side [Diverge](https://shishijifes.com) scripts. To do so, run `/scripts/BuildApp.cpp` using your C/C++ compiler. The resulting combined and minified files will be placed in `/src/assets/builds` (this does not require further mention). The code for the article editor is located within the directory`/src/assets/editor` and will also be compiled by the C++ script. The server-side scripts are primarily located within the directory `/src/server/handler` and are, unfortunately, written using meaningless classes (I apologize for the unconventional coding style).
