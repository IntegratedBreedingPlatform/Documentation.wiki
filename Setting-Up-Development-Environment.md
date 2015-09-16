Go to [DBSCripts/seuputils] (https://github.com/IntegratedBreedingPlatform/DBScripts/tree/master/setuputils)

//TODO Move the content from DBSCripts/seuputils to here.

## Front End Development

The recommended front end development environment is [Sublime Text](http://www.sublimetext.com/). The following are our recommended setup instructions for this development environment:
* Install [Sublime Text](http://www.sublimetext.com/).
* Install [Node.js](https://nodejs.org/en/) (and npm which comes with Node).
* Install [JSHint](https://www.npmjs.com/package/jshint) globally via npm, using `npm install jshint -g`
* Via the Sublime Package Manager, install the following packages
 * [SublimeLinter](http://www.sublimelinter.com/en/latest/)
 * [SublimeLinter-jscs](https://packagecontrol.io/packages/SublimeLinter-jscs)
 * [SublimeLinter-jshint](https://github.com/SublimeLinter/SublimeLinter-jshint)
* Get the [JSCS](https://github.com/leafn0de/javascript/blob/master/linters/.jscsrc) and [JSHint](https://github.com/leafn0de/javascript/blob/master/linters/.jshintrc) config files from our [Leafnode JavaScript repoository](https://github.com/leafn0de/javascript) and place them in the folder that you check out all of your source code into. JSHint and JSCS will walk up the folder structure from the file you have open, so if you put them at the highest level, you will only need to have one copy of each in a single location.
* In Sublime, under _Preferences_ -> _Settings - User_ add the following settings:
````
"detect_indentation": false,
"ensure_newline_at_eof_on_save": true,
"tab_size": 4,
"translate_tabs_to_spaces": false,
"trim_trailing_white_space_on_save": true,
````
