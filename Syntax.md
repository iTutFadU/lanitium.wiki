# Syntax

**Comments can now be multiline: `/* comment */`**

Numbers can now be written in binary, like `0b1101`. They can also now start with a `.` and contain underscores.

For example: `.123`, `1_024`, and `0x_4__5_6_` are all valid. But `._5`, `0_b10`, and `_4.2` aren't.

# Strings

Lanitium adds more character escapes and new string types.

### List of all character escapes

From Scarpet:
- `\\` -> `\ ` (`\x5c`)
- `\'` -> `'` (`\x27`)
- `\n` -> New line (`\x0a`)
- `\t` -> Tab (`\x09`)
- `\r` -> Carriage return (`\x0d`), previously unavailable in Scarpet

Added in lanitium:
- `\f` -> Form feed (`\x0c`)
- `\b` -> Backspace (`\x08`)
- `\s` -> Space (`\x20`)
- `\xHH` - ASCII character in hex
- `\uHHHH` - Unicode character in hex
- `\U00HHHHHH` - Unicode code point in hex
- `\N{Name}` - Unicode code point by name

If none of the above match, the backslash is skipped and the next character is added as is.

## New string types

### Multiline strings

Lanitium adds better multiline strings. This version is a bit different from other programming languages':
- First, on the starting line of multiline strings, only comments and closing quotes are allowed. Whitespace is ignored for the starting line.

  So `'''string'''` is invalid, but `''' '''` and `''' /* comment */ '''` are.

- Second, the ending line can only include a closing `'''` and indentation. The indentation is determined as the base for lines in between and is removed before constructing the string.

  For example:
  ```py
  print '''
      Multiline
      string
  
    Less indentation
        More indentation
      ''';
  ```
  will output
  ```
  Multiline
  string
  
  Less indentation
    More indentation
  ```

- Although it is generally recommended to escape triple quotes (`\'''` or `\'\'\'`), they are allowed inside multiline strings as long as they aren't at the beginning of the line.

Multiline strings don't allow the use of `$` as new lines in /command mode, so they're pretty much only useful in file.sc mode.

### Raw strings

Raw strings are simple: they don't have escape characters.

A raw string begins with any amount of `#` followed by a quote. It will only end after another quote immediately followed by the same amount of `#` as before the starting quote.

Example: `##'raw #' stri\ng with \ and ''##` -> `raw #' stri\ng with \ and '`

# Indexing and function calls

Indexing (element access) can now be performed using square brackets, like `arr[1]`, `data['key']`, or `item[2]['components']` instead of `arr:1`, `data:'key'`, and `item:2:'components'` respectively.

Functions can now be called directly with a map, like `to_nbt{'NoGravity' -> true}` and with a string, like `print 'Hello, World!'`.