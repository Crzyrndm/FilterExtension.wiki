Filter nodes contain a series of boolean checks to determine if a part should exist in that category. All Check nodes encompassed by a single filter are combined using a boolean AND operation. Filter nodes only have a single property of their own, which inverts the result.

Key: "invert"  
boolean specifying whether a part must pass all Checks, or if it must NOT pass any checks. A value of false is the default (pass all checks)