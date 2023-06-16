For the pre-commit hooks, Husky (https://typicode.github.io/husky/#/) and lint-staged (https://www.npmjs.com/package/lint-staged) are used.

Husky is used to configure a pre-commit that executes lint-staged in the code directory:

```
cd ./Code
npx lint-staged
The pre-commit hook is a Bash script that is located under /.husky/pre-commit.
```

lint-staged executes commands for each file that is staged. The commands to be executed are defined in the package.json. Currently, it is configured that Prettier is executed for all JS, TS, HTML, CSS, and JSON files in the src folder. Additionally, the linter is executed for all TS files in the src folder.

```
"lint-staged": {
    "./src/**/*.{js,ts,html,css,json}": [
      "npx prettier --write"
    ],
    "./src/**/*.{js,ts}": [
      "npx eslint --fix"
    ]
  }
```
Note: The --fix flag of the linter attempts to automatically make optimizations to the existing code.