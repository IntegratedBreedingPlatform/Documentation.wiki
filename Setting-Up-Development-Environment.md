See [DBSCripts/seuputils] (https://github.com/IntegratedBreedingPlatform/DBScripts/tree/master/setuputils) readme.

## IDE
### Intellij
_In progress_
#### Folder exclusion
Mark the following directories as **excluded**, as it slows down the indexing process considerably (specially the file node/yarn/dist/lib/cli.js):
* Fieldbook/src/main/webapp/node
* Workbench/src/main/jhipster/node
* Workbench/src/main/web/node

![intellij-node-exclude](https://user-images.githubusercontent.com/19394293/65626339-b290ad00-dfa3-11e9-8b9a-10c7e921e5d9.png)

## Front End Development

The recommended front end development environment is [Sublime Text](http://www.sublimetext.com/). The following are our recommended setup instructions for this development environment:
* Install [Sublime Text](http://www.sublimetext.com/).
* Install [Node.js](https://nodejs.org/en/) (and npm which comes with Node).
* Install [JSHint](https://www.npmjs.com/package/jshint) globally via npm, using `npm install jshint -g`
* Install [JSCS](http://jscs.info/overview) globally via npm, using `npm install jscs -g`
* Install [Sublime Package Control](https://packagecontrol.io/installation)
* Via the [Sublime Package Manager](https://packagecontrol.io/docs/usage), install the following packages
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
"folder_exclude_patterns":
[
	".sass-cache",
	".git"
]
````
* Once you are ready to work on a particular repository, e.g. Workbench, in Sublime, open _Project_ -> _Add Folder to Project..._ and add the folder containing the source code for that repository.
* Select _Project_ -> _Save Project As..._ and save the project with the repo name, e.g. `workbench.sublime-project`.
* Select _Project_ -> Edit Project and add the `folder_exclude_patterns` with values that correspond to folders that we don't need to appear in the sublime folder explorer or in search results, e.g. `"folder_exclude_patterns": ["logs", "nsis", "target", "pipeline", "schema", ".settings", "webapp", "node", "node_modules", "reports", "coverage", "java", ".externalToolBuilders"]`
* Do the same with `file_exclude_patterns`, e.g. `"file_exclude_patterns": ["*.classpath", "*.project"]`