# Generic Object Notation

Formerly known as VSON, now known as GON. GON is a custom file format I personally developed that supports everything that JSON does while also supporting single and multiple line comments and uses ',' and '\n' as value deliminators and '=' and ':' as key-value separators. Here's some examples.

The parser ignores preceding whitespace.

### Primitives
```
boolean_value = true
int_value = 23912
float_value = 23892.432F
str_value = "example string"
//This is a comment, it will be ignored by the parser.
char_value = 'c'
```
GON interprets this text as a map of various primitives. Internally it is parsed as a Map<String,Object>.

### Maps
```
map = {
    //Note that each entry here is separated by newlines.
    key = "value"
    tree = 9
    //Empty inner map.
    inner_map = {

    }
    //Comma-separated entries can be stored in the same map as those separated by newlines.
    lineless=1,str_v="str_v",last_value=99
}
```
In GON all maps are started with '{' and ended with '}'. Entries are separated either by newlines or commas. Comments can exist within maps.
### Collections
```
list = {
    1
    2
    3
    "four"
    'V'
    //This is binary for 6, but I think you knew that. I just wanted to include a comment in this example.
    "00000110"
    //Yes, this is legal.
    [7,[8],9]
    {
        ten=10
    }
}
```
In GON all maps are started with '[' and ended with ']'. Values are separated either by newlines or commas. Comments can exist within collections.
