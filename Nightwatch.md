# NIGHTWATCH

Nightwatch is a JavaScript testing framework that uses Node.js and the W3C WebDriver API.  

Documentation: https://github.com/nightwatchjs/nightwatch-docs  
Getting Started: http://nightwatchjs.org/getingstarted  
Requirements: npm, Node.js

To run the tests:

* clone the repo
* cd into automation-tests/nightwatch
* install dependencies

> $ npm install

* run Nightwatch

UNIX/Linux:
> $ ./node_modules/.bin/nightwatch

Windows:
> $ ./node_modules/.bin/nightwatch -e firefox-windows

This is a symbolic link that points to ./node_modules/nightwatch/bin/nightwatch. If you encounter any issues, check if your .gitignore excludes folders necessary for npm.