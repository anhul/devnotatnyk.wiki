## General
Bash stands for Bourne Again Shell and it is the default shell on many Linux distributions today. It is also a sh-compatible shell and offers practical improvements over sh for programming and interactive use which includes:

- Command line editing
- Job Control
- Unlimited size command history
- Shell Functions and Aliases
- Unlimited size Indexed arrays
- Integer arithmetic in any base from two to sixty-four

## Variables

```bash
#!/bin/bash
# Variable name examples
int=10

var_str="just string"

var1=1

UPPER=0

_underscr="A"

echo $int
echo $var_str
echo $var1
echo $UPPER
echo $_underscr
```
>Note! No whitespace is allowed between the variable name, the equals sign, and the value
## Difference between single and double quotes in Bash

**Single Quotes**

Enclosing characters in single quotes (') preserves the literal value of each character within the quotes. A single quote may not occur between single quotes, even when preceded by a backslash.

**Double Quotes**

Enclosing characters in double quotes `""` preserves the literal value of all characters within the quotes, with the exception of `$`, `` ` ``, `\`, and, when history expansion is enabled, `!`. The characters `$` and `` ` `` retain their special meaning within double quotes (see Shell Expansions). The backslash retains its special meaning only when followed by one of the following characters: `$`, `` ` ``, `"`, `\`, or newline. Within double quotes, backslashes that are followed by one of these characters are removed. Backslashes preceding characters without a special meaning are left unmodified. A double quote may be quoted within double quotes by preceding it with a backslash. If enabled, history expansion will be performed unless an `!` appearing in double quotes is escaped using a backslash. The backslash preceding the `!` is not removed.

## References
1. [Bash variables and command substitution](http://www.compciv.org/topics/bash/variables-and-substitution/)
2. [Bash Scripting Tutorial for Beginners](https://linuxconfig.org/bash-scripting-tutorial-for-beginners)
3. [Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/index.html#SEC_Contents)
4. [Bash shell scripting](https://devhints.io/bash)