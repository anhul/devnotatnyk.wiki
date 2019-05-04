- [Links](#links)
  - [External links](#external-links)
  - [Links inside document](#links-inside-document)
  - [Blockquote](#blockquote)
  - [Tables](#tables)

## Links
### External links
```
[Description](http://google.com.ua)
```
Result:

[Description](http://google.com.ua)

### Links inside document
Just one `#` for all heading sizes, no space between `#` and anchor name, anchor tag names must be lowercase, and delimited by dashes if multi-word.

```
  - [Integers](#integers)
  - [Float numbers](#float-numbers)

##### Integers
##### Float numbers
```
Result:

 - [Integers](#integers)
 - [Float numbers](#float-numbers)

##### Integers
##### Float numbers

## Blockquote
```
> Note! This is some text.
```
Result:

> Note! This is some text.

## Tables
Markdown table syntax is quite simple. It does not allow row or cell spanning as well as putting multi-line text in a cell. The first row is always the header followed by an extra line with dashes "-" and optional colons ":" for forcing column alignment. 

| Tables   |      Are      |  Cool |
|:---------|:-------------:|------:|
| col 1 is |  left-aligned | $1600 |
| col 2 is |    centered   |   $12 |
| col 3    | right-aligned |    $1 |

### References
[1. GitHub Flavored Markdown Spec](https://github.github.com/gfm/)

