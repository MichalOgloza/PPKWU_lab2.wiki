## Functionality:
This API allows you to count characters of various types(lower case, upper case, digit, special character) in given string.

## Enpoints:
"/" - home page containing API description, <br/>
"/count/[your string]" - gets a string as an argument and returns json containing informations about characters in given string.

## Example of use:
Typing "/count/H3ll0W0rld!" will return following result: <br/>
{ <br/>
digit_count : 3 <br/>
lower_count : 5 <br/>
special_count : 1 <br/>
upper_count : 2 <br/>
}
## Use cases:
This API might be helpful for password validation when we require password containing capital letter and special character for example.<br/>
It also will be usefull when we have to make sure that user login does not contain special character.
