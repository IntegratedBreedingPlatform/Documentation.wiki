# General
* All files must be formatted using hard tabs set to 4 spaces
* All unnecessary code must be removed, i.e. empty blocks, commented out code, unused variables, unused functions etc.
* All user facing text must be internationalized
* All trailing whitespace must be removed

# Front End

## HTML
* Use lowercase for all element names, attributes, attribute values, CSS selectors, properties and property values
* Use the HTML5 doctype: `<!DOCTYPE html>`
* HTML must be valid
* Use HTML semantically, each element should be used for what it has been created for, i.e. use `p` for paragraphs, `a` for anchors etc.
* Do not write CSS styles inline in HTML. It should be written in a CSS file and included in the `head`
* Do not write JavaScript inline in HTML. It should be written in a JavaScript file and included at the bottom of the `body`
* Use a new line for every block, list or table element and indent every such child element
* Declare classes and ids using `hyphenated-lower-case`
* Only use an id on an element if you can guarantee that it will be the _only_ element with that id on the page, otherwise use a class

## JavaScript


## CSS
* CSS must be valid
* Use meaningful class names. Don't use cryptic names that someone couldn't understand without an explanation.
* Avoid qualifying id and class names with type selectors, i.e. don't use `div.error {}` instead use `.error`
* Prefix classes with a short, meaningful prefix related to the module or feature that this class is for, e.g. `om-title` is for styling the title of the Ontology Manager.
* Omit units after "0" values, e.g. `margin: 0;`
* Avoid user agent detection and CSS "hacks" such as `!important`
* Order declarations with [this ordering](http://codeguide.co/#css-declaration-order)
* Use a semicolon after each declaration
* Put each selector and declaration on a new line


# Back End
Follow [Google's Java standards](http://google-styleguide.googlecode.com/svn/trunk/javaguide.html).

Import the following formatter and code clean up settings into Eclipse. These settings follow Google's Java standards.
* [Formatter](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/eclipseSettings/leafnode-google-formatting.xml)
* [Clean up](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/eclipseSettings/leafnode-google-cleanup.xml)

These can be run in Eclipse via _Eclipse Code Window_ > _Right Click_ > _Source_ > _Format_ and _Eclipse Code Window_ > _Right Click_ > _Source_ > _Cleanup_.
