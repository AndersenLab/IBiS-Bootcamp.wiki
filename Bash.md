# Getting Started

Bash is a somewhat challenging language. However, while it can take time to learn some of its intricacies, it is extremely fast. Fortunately, most tasks you can use python for, but if you need speed bash will suit you well.

The following site serves as a good introduction to bash.

* [Bash Introduction](http://mywiki.wooledge.org/BashGuide)

#### One-Liners

One-liners are single line programs. Bash/Unix allows you to use pipes ("|") which serve to bridge the output from one program into input in the next. This allows one to chain commands together and accomplish relatively complex tasks in a single line. Stephen Turner has put together a great set of bioinformatics-related one liners.

* [Bioinformatics One-Liners](https://github.com/stephenturner/oneliners)

#### Useful Commands

##### ls
##### cd
##### echo
##### paste
##### tr 
##### cut
##### wc
##### sort
##### uniq 
##### sed
##### awk

## Command Line Utilities (CLI)

#### Datamash

Datamash is a command line based program that allows you to produce statistics and work with data quickly from the command line. [More Here](http://www.gnu.org/software/datamash/).

__Install__

`brew update && brew install datamash`

__Example Usage__

    # sum the values in the first column
    seq 10 | datamash sum 1
    55