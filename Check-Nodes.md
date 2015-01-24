Check nodes specify a single pass/fail test for each part. They have 3 properties, the check type (name, module, etc.), the value to check against, and a boolean specifying whether a part should pass or fail this test for the Check to return true.

Key: "type"  
The category of check to be performed. As of 1.1, there are 8 valid types: moduleTitle, name, title, resource, tech, manufacturer and custom. More details can be found on the [Check Types page](https://github.com/Crzyrndm/FilterExtension/wiki/Check-Types).

Key: "value"  
a string to perform the test against.

Key: "invert"  
Optional boolean specifying whether the result of a check should be inverted. true inverts the result, false is used if not specified

Key: "contains"  
Optional boolean applicable only to module*, resource, propellant, and size type checks. Default is true, if false the check will return true if there is something NOT listed in the check contained by the part