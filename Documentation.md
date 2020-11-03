## Functionality:
This API allows you to count characters of various types(lower case, upper case, digit, special character) in given string

## Enpoints:
"/" - home page containing API description
"/count/<your string>" - gets a string as an argument and returns json containing informations about characters in given string

## Example of use:
Typing "/count/H3ll0W0rld!" will return
digit_count : 3
lower_count : 5
upper_count : 2
special_count : 1 

## Use case:
This API might be helpful for password validation when we require password containing capital letter and special character for example.
