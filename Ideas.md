## MD5 checker
Send in a value and its SHA1 hash. Service then checks the value against SHA1, if its fine, sends back the MD5 hash of the value supplied. Otherwise it errors saying “MD5 generation could not be performed as SHA1 HASH does not match”

## Empty String
Returns an empty string

## Truncate
Randomly truncates the string provided

## Quote By
Send in a string, and it returns it as a quote from a random person
eg “I really like cats” -> “ ‘I really like cats’ - Barack Obama”

## Convert To Number
accepts a value
if the value is a number, returns the number
if the value is not a number, returns an error “Could not convert ‘x’ to a number”

## Counter
Adds 1 to the count, and returns.
The count is global to the site.