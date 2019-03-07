## Metacharacters
Complete list of metacharacters

`. ^ $ * + ? { } [ ] \ | ( )`

**Some properties of metacharacters**
- precede them with a backslash to remove their special meaning: `\[` or `\\` matches `[` or `\`.
- metacharacters are not active inside character classes []: `[*+]` matches `*` or `+`.
- `^` as the first character in the character class has special meaning, `[^ab]` matches any character except `a` and `b`.

## RE syntax 
**Character matching symbols**

`.`

(Dot.) In the default mode, this matches any character except a newline. If the DOTALL flag has been specified, this 
matches any character including a newline.

`^`

(Caret.) Matches the start of the string.

`$`

Matches the end of the string.

`\d`

Matches any decimal digit; this is equivalent to the class `[0-9]`.

`\D`

Matches any non-digit character; this is equivalent to the class `[^0-9]`.

`\s`

Matches any whitespace character; this is equivalent to the class `[ \t\n\r\f\v]`.

`\S`

Matches any non-whitespace character; this is equivalent to the class `[^ \t\n\r\f\v]`.

`\w`

Matches any alphanumeric character; this is equivalent to the class `[a-zA-Z0-9_]`.

`\W`

Matches any non-alphanumeric character; this is equivalent to the class `[^a-zA-Z0-9_]`.

**Symbols used to repeat things**

`*`

Causes the resulting RE to match 0 or more repetitions of the preceding RE, as many repetitions as are possible.
-  `ab*` will match `a`, `ab`, or `abbbbbb...`.

`+`

Causes the resulting RE to match 1 or more repetitions of the preceding RE. 
- `ab+` will match `ab` or `abb...`, it will not match just `a`.

`?`

Causes the resulting RE to match 0 or 1 repetitions of the preceding RE. 
- `ab?` will match either `a` or `ab`.
