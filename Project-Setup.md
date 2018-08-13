## Commands

The root package.json defines scripts to build, test and deploy the Kentan packages.
You can use your preferred package manager to execute them.

|Command|Description|
| ----- | --------- |
|docs|Starts local web server (http://127.0.0.1:4177) hosting the documentation|
|build|Runs production build for each package|
|test|Runs tests and generates coverage reports for each package|
|release|Increases Version number based on conventional commit messages & deploys each package to npm|

#### Usage Example

```bash
# Using NPM
npm run docs

# Using YARN
yarn docs
```