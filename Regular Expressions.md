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