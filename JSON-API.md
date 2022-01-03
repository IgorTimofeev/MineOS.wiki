
This library allows to simplify internet requests, to serialize Lua tables as POST-data, to perform URL-safe encoding, to instantly download or run files on HDD.

| Contents |
| - |
| [json.encode](#jsonencodemixed-data-string-result) |
| [json.decode](#jsondecodestring-data-mixed-result) |

### json.**encode**(*mixed* data): *string* result

Attempts to encode given `data` to JSON string. If some `data` content has unsupported type or if it recursively links to itself, then error will be thrown. Supported data types:

 - Table
 - String
 - Number
 - Boolean
 - Nil

Example:

```lua
json.encode({
  testString = "hello world",
  testTable = {
    testArray = [1, 2, 3]
    testNumber = 123,
    testBool = true,
    testNil = nil,
  }
})
```

Result:

```lua
> "{
 \"testString\": \"hello world\",
  \"testTable\": {
   \ "testArray\": [
	  1,
	  2,
	  3
    ],
    \"testNumber\": 123,
    \"testBool\": true,
    \"testNil\": nil
  }
}"
```

### json.**decode**(*string* data): *mixed* result

Attempts to interpret given `data` string as JSON object and convert it to Lua type

Example:

```lua
json.decode({
  \"test\": 123,
  \"hello\": \"world\"
}")
```

Result:

```lua
> {
 test = 123,
 hello = "world"
}
```