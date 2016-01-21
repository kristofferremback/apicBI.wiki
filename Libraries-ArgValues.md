# Argument Values (ArgValues)
* Location: /lib/argValues.js
* Requirements: [bluebird](https://github.com/petkaantonov/bluebird) library
* Purpose: Reading arguments passed from command line into js object

Any argument passed when executing js-file with node can be read using this library. Arguments are passed by prefixing either with - (dash) or -- (double dash) and is fetched by calling the ArgValues function. Example:

`new ArgValues(['argument1', 'argument2'])`

The function has an optional parameter for specifying required parameters passed as an array. If any required parameter is not included in the command the ArgValues function will fail using the reject() function of bluebird.

