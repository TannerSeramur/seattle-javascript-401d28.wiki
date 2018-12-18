# Node Ecosystem
## Modules
### CommonJS module system
* based on the require function
* `const { NAMEHERE } = require("./src");`
* `module.exports = {};`
* When a string that does not look like a relative or absolute path is given to require, it is assumed to refer to either a built-in module or a module installed in a node_modules directory
### The file system module
* One of the most commonly used built-in modules in Node is the fs module, which stands for file system
* exports functions for working with files and directories
* allows you to work with the file system on your computer
* `const fs = require('fs');`
* Common use to read, create, update, delete, and renaming files
### The HTTP module
* provides functionality for running HTTP servers and making HTTP requests
* `const http = require("http");`
* allows Node.js to transfer data over the Hyper Text Transfer Protocol
* create an HTTP server that listens to server ports and gives a response back to the client
* Use the `createServer()` method to create an HTTP server
