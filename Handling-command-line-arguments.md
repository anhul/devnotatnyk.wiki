# Module `sys`
The ``sys`` module implements the command line arguments in a simple list structure named `sys.argv`.

Each list element represents a single argument. The first one - `sys.argv[0]` is the name of the Python script.
The other list elements `sys.argv[1]` to `sys.argv[n]` are the command line arguments 2 to n. As a delimiter between the arguments, a space is in use.
The number of arguments can be obtained by using `len()` function.

# Module `argparse`
Module `argparse` figures out how to parse command line arguments out of `sys.argv`.

## Creating a parser
```
parser = argparse.ArgumentParser(description="The purpose of the script")
```
## Adding arguments
```
parser.add_argument("infile", help="md file to be processed")
```
    

## Parsing arguments
```
args = parser.parse_args()
```