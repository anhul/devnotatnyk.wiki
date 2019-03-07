## Metacharacters
Complete list of metacharacters

`. ^ $ * + ? { } [ ] \ | ( )`

**Some properties of metacharacters**
- precede them with a backslash to remove their special meaning: `\[` or `\\` matches `[` or `\`.
- metacharacters are not active inside character classes []: `[*+]` matches `*` or `+`.
- `^` as the first character in the character class has special meaning, `[^ab]` matches any character except `a` and `b`.

## RE syntax 
`.`

(Dot.) In the default mode, this matches any character except a newline. If the DOTALL flag has been specified, this 
matches any character including a newline.

`^`

(Caret.) Matches the start of the string.

`$`


