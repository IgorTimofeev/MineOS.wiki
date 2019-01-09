This library is provided as default global variable by OpenComputers and supports some UTF-8 string operations that couldn't be handled via pure Lua, especially Lua 5.2.

| Contents |
| - |
| [unicode.char](#unicodechar-string-result) |
| [unicode.len](#unicodelenstring-value-int-length) |
| [unicode.sub](#unicodesubstring-value-int-from-int-to-string-substring) |
| [unicode.lower](#unicodelowerstring-value-string-lowervalue) |
| [unicode.upper](#unicodeupperstring-value-string-uppervalue) |
| [unicode.reverse](#unicodereversestring-value-string-reversedvalue) |

### unicode.**char**(...): *string* result

Work the same way as `string.char`, but returns UTF-8 aware version of result. The arguments may be in the full UTF-8 range, not just ASCII.

```lua
unicode.char(1040, 1041, 1042, 1043, 1044)
```

```lua
> АБВГД
```

### unicode.**len**(*string* value): *int* length

Work the same way as `string.len`, but returns UTF-8 aware version of result:

```lua
unicode.len("Иди на хуй")
string.len("Иди на хуй")
```

```lua
> 10
> 18
```

### unicode.**sub**(*string* value, *int* from[, *int* to]): *string* substring

Work the same way as `string.sub`, but returns UTF-8 aware version of result:

```lua
unicode.sub("Лёшка-картошка", 3, -4)
```

```lua
> "шка-карто"
```

### unicode.**lower**(*string* value): *string* lowerValue

Work the same way as `string.lower`, but returns UTF-8 aware version of result:

```lua
unicode.lower("ПиЗдОПрОёБиНа")
```

```lua
> "пиздопроёбина"
```

### unicode.**upper**(*string* value): *string* upperValue

Work the same way as `string.upper`, but returns UTF-8 aware version of result:

```lua
unicode.upper("ЗаЛуПкА")
```

```lua
> "ЗАЛУПКА"
```

### unicode.**reverse**(*string* value): *string* reversedValue

Work the same way as `string.reverse`, but returns UTF-8 aware version of result:

```lua
unicode.reverse("Мяу-мяу")
```

```lua
> "уям-уяМ"
```