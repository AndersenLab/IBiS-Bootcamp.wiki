## What are Regular Expressions?

Although not the most illustrative of names, __regular expressions__ are a powerful tool that you can use within [[R]], [[Bash]], or [[Python]]. Essentially, a regular expression is a way of specifying a pattern that you want to search for. These can be slightly challenging at first, but they are very powerful.

For example, suppose you a text file, chomosomes.txt with the following:

```
chrI Gene_A
chrII Gene_B
chrIII Gene_C
chrIV Gene_D
chrV Gene_E
chrX Gene_F
```

If you wanted to pull out only lines with chromosomes 1, 2 or 3, you could use __grep__ (a bash command) to search for the following pattern:

`grep 'chr[I]+' chromosomes.txt`

<img src="http://cl.ly/image/3w363P2b172E/Screen%20Shot%202014-09-07%20at%209.36.30%20PM.png" width="200px" />

This would match the first three lines:

```
chrI Gene_A
chrII Gene_B
chrIII Gene_C
```

## Regular Expression Resources

* [[Regular Expressions Tutorial|http://regexone.com/]] - Learn how to use regular expression here!
* [[Regex Pal|http://regexpal.com/]] - Test regular expressions online.

## Regular Expressions in R, Bash, and Python

### Bash

Regular expressions can be used to search files using `grep`. Additional 'flavors' of grep are available:

* __egrep__ - for extended functionality.
* __zgrep__ - grep that can be used with some types of compressed files.

### R

Regular expressions are implemented in a variety of commands. Check out some of these:

* sub()
* gsub()
* grep()
* regexpr()
* gregexpr()

### Python

Regular expressions are implemented within the `re` module.

* [[Regular Expression in Python Guide|http://www.pythonforbeginners.com/regex/regular-expressions-in-python]]