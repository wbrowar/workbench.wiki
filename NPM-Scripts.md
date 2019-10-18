NPM Scripts may be added depending on what type of project you are creating. Check the `package.json` file to see what scripts are available after installation is complete.

| Script | Description |
| --- | --- |
| `cnvm` | Changes the version of node using [nvm](https://github.com/nvm-sh/nvm). This also serves as a reference as to which version of node the project was originally built with. |
| `ci:build` | The build script used in CI environment like Buddy, GitLab, or GitHub Actions. |
| `commit` | Prompts you for a `git` message, stages all new changes, then pushes the changes to your repo. |
| `component` | Add or move a component into your project‘s `_source/_components` directory. |
| `cssd` | Use Craft Scripts to pull down uploaded assets and the specified database. |
| `cssdb` | Pulls down only the database using Craft Scripts. |
| `deploy` | Prepares code for commit to a repo that triggers CI deployment. |
| `dev` | Development build that processes templates and theme files. |
| `prebuild` | A set of tasks done before handing a build off to a third-party build process. |
| `prod` | Completes the build script in `production` mode. |
| `pub` | Completes the build script in `production` mode, then makes a copy in the `release` directory. |
| `start` | Does a `git pull`, updates NPM and Composer dependencies, then runs the `watch` script. |
| `update` | Updates Node and Composer dependencies. |
| `watch` | Completes the development build, then watches files in the `_source` folder for changes. |

If you use an `.alias` file for command line aliases, here are shortcuts for these scripts.

```bash
alias comp="npm run component"
alias cssd="npm run cssd"
alias cssdb="npm run cssdb"
alias dep="npm run deploy"
alias dev="npm run dev"
alias prod="npm run prod"
alias pub="npm run pub"
alias start="npm run start"
alias update="npm run update"
alias watch="npm run watch"
```