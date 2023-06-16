On this page you find information on how to set up the coding environment to start working on this project.

# Prerequisits and Basics
- IDE: Visual Studio Code (https://code.visualstudio.com/) or WebStorm (https://www.jetbrains.com/de-de/webstorm/)
- Coding Language: TypeScript (https://www.typescriptlang.org/)
- Node.js (Version 18.15.0 LTS) installation must be present (https://nodejs.org/en/)
- Eslint is used (https://typescript-eslint.io/)
- Prettier is used (https://prettier.io/docs/en/install.html)
- npm is used as a packetmanager
   - In case you ask yourself about npx, it ships with npm and lets you run installed tools locally.


# Scripts
The following scripts can be used with the **npm run "script"** Syntax (
No quotation marks in shell needed ;)) . Therefore they are available in the package.json file of the project.

| Name     | Function                                                         |
| ------   | ------                                                           |
| build    | Runs the TypeScript Compiler (tsc)                               |
| dev      | Starts the developement envirement                               |
| test     | Runs all tests                                                   |
| coverage | Runs all tests                                                   |
| lint     | Lints all Files except the one marked in the .eslintignore       |
| pretti   | Prettiers all Files except the one marked in the .prettierignore |
| prepare  | husky install                                                    |

# Command

**Run TypeScript-Compiler**
- tsc "nameOfFileToCompile" => Compiles one file into a JavaScript Files
- tsc --build => Compiles the whole project into Javascript Files


**Run Eslint**
- npx eslint path
  - npx eslint "filename" => einzelnes File prüfen
  - npx eslint . => ganzes Verzeichnis prüfen

**Run Prettier**
- npx prettier --write . => all Files in the directory! Caution, DO NOT use, it is dangerous as the .prettierignore may not be properly maintained ;)
- npx prettier --write "path" => run for a specific directory or file

**Run Dev-Envirement**
- It means the typescript-compiler is running and therefore compiles all the ts-files in realtime to js-files
- tsc --watch
