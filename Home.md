# Typescript basics

## How to init a new TS project?
###### Testing with jest in TypeScript
https://itnext.io/testing-with-jest-in-typescript-cc1cd0095421 <br>
https://www.typescriptlang.org/docs/handbook/tsconfig-json.html <br>
https://bobbyhadz.com/blog/typescript-cannot-use-import-statement-outside-module

## What is package.json?

https://docs.npmjs.com/cli/v8/configuring-npm/package-json#dependencies <br>

package.json is a file used in Node.js projects to define the project's metadata, including its name, version, dependencies, scripts, and other configuration information.

The package.json file is located in the root directory of the project and is created using the npm init command or by manually creating the file.

Some common properties of a package.json file include:

name: the name of the project. <br>
version: the version of the project. <br>
description: a short description of the project. <br> 
main: the main entry point of the project (e.g., index.js). <br>
dependencies: a list of packages required by the project in production. <br>
devDependencies: a list of packages required by the project during development. <br>
scripts: a set of scripts that can be executed using the npm run command. <br>

The package.json file is important because it allows other developers to easily understand the dependencies and configuration of the project. It also allows for easy distribution of the project by specifying the necessary packages and scripts needed to run the project.

## What is the difference between dependencies and devDependencies in package.json?

In a package.json file in a Node.js project, dependencies and devDependencies are both used to list the packages that the project depends on. However, there is a key difference between the two.

dependencies is used to specify packages that the project requires to run in production, while devDependencies is used to specify packages that the project requires during development.

Packages listed in dependencies are typically essential to the functioning of the project, and are installed when the project is deployed or installed. These might include packages like Express.js, Mongoose, and other core dependencies.

Packages listed in devDependencies are only needed during development and are not required for the project to run in production. These might include packages like testing frameworks, development tools, and other packages that help streamline the development process. Examples include packages like Jest, Mocha, Gulp, Babel, and many others.

One important thing to note! is that when you run <code>npm install</code> to install the packages for your project, only the packages listed in dependencies are installed by default. If you want to also install the packages listed in devDependencies, you need to use the --dev flag, like this:

<code>npm install --dev</code>

This will install both the dependencies and devDependencies for your project.

## What are npm run and npm ci?

<code>npm run</code> is a command used to execute scripts defined in the scripts section of a package.json file in a Node.js project.

When you run npm run followed by the name of a script, npm will look for the script in the scripts section of the package.json file and execute it.

For example, consider the following scripts section in a package.json file:
<code>
"scripts": {
  "start": "node app.js",
  "test": "jest"
}
</code>

Here, the scripts section defines two scripts: start and test.
When you run <code>npm run start</code>, npm will execute the command node app.js.<br>
When you run <code>npm run test</code>, npm will execute the command jest.<br>

<code>npm run</code> is a useful command because it allows you to define and execute custom scripts for your project. You can define scripts to start your application, run tests, build your project, deploy your application, and much more. You can also define custom scripts that run multiple commands in sequence.<br>

<code>npm ci</code> is a command used in a Node.js project to install packages from the package-lock.json file, ensuring that the project is using the exact versions of the packages specified in that file.

The <code>npm ci</code> command is similar to <code>npm install</code>, but it is intended for use in continuous integration (CI) and automated build environments, where reproducible builds are important.

When you run <code>npm ci</code>, npm will remove any existing node_modules directory and install the packages specified in the package-lock.json file. It will not install any packages that are not listed in the lock file, and it will not update any packages to a newer version.

The <code>npm ci</code> command is faster and more reliable than <code>npm install</code> because it does not perform any dependency resolution or updates. It simply installs the packages specified in the lock file exactly as they are listed.

It is recommended to use <code>npm ci</code> instead of <code>npm install</code> in automated build and deployment processes, to ensure that the same versions of packages are used consistently across different environments.

## How to add new dependencies to TS project?

To add a new dependency to a TypeScript project, you can use npm or yarn package managers. Here are the steps to follow:

1. Open a terminal or command prompt and navigate to the root directory of your TypeScript project.

2. Install the new dependency using either npm install or yarn add. For example, to install jest, you can run: <br>
<code> npm install --save-dev jest </code>

This will install Jest and update your package.json file with the new development dependency.
