#### What is Bash?


#### How do I learn Bash?

Bash is a somewhat challenging language. However, while it can take time to learn some of its intricacies, it is extremely fast. Fortunately, most tasks you can use python for, but if you need speed and efficiency bash will is frequently the quickest and easiest tool.

The following site serves as a good introduction to bash.

* [Bash Introduction](http://mywiki.wooledge.org/BashGuide)

#### Bash Profile

Your __bash profile__ is a file that is run every time you open a new terminal window. It can be used to store specialized settings, shortcuts, functions for common tasks, and more.

[[Learn how to create and edit your bash profile|Bash Profile]].

#### Useful Commands

##### man

Use `man` to bring up the manual page for a given command.

```shell
man ls
```

* "man pages" can be browsed by using the __up__ and __down__ arrows. 
* Find key words within man pages by pressing __/__, typing a phrase, and hitting enter. Cycle through the search term by pressing __n__.

##### ls

Use `ls` to list files and folders in your current directory.

```shell
$ ~/Music/> ls
GarageBand/ Spotify/    iPod/       iTunes/
```

##### cd

Change directories.

```shell
cd # by itself, cd takes you to your home directory.
cd .. # Move up one directory
cd experiments/ # Move down into a folder named 'experiments'
```

##### echo

Use echo to print text or variables.

```shell
echo "Hello World!"
my_var=1
echo $my_var
```

##### cat

`cat` is short for `concatenate`. Use `cat` to join to files together, or more generally to start printing a file to output. `cat` is extremely useful for initiating a piped command.

```shell
cat file1.txt # Outputs text contained in file1
cat file1.txt file2.txt # Joins file1 and file2
```

##### head / tail

Use `head` or `tail` to view the beginning or end of a file.

```shell
head file1.txt # Displays the first few lines of a file.
tail file1.txt # Displays the last few lines of a file.
head -n 50 file1.txt # Displays the first 50 lines of a file.
```

##### paste

Use `paste` to merge corresponding or subsequent lines of files. Paste is kind of like the opposite of `cat`, it merges columns rather than rows. So if you have two files with corresponding lines, you can merge them using `paste`.

```shell
paste file1_genes.txt file1_expression.txt > gene_expression.txt
```

_Important!_ The lines must correspond in both files.

##### tr 
##### cut
##### wc
##### sort
##### uniq 
##### sed
##### awk


#### Variables

#### Pipes

#### Loops

#### .bash_profile

#### One-Liners

One-liners are single line programs. Bash/Unix allows you to use pipes ("|") which serve to bridge the output from one program into input in the next. This allows one to chain commands together and accomplish relatively complex tasks in a single line. Stephen Turner has put together a great set of bioinformatics-related one liners.

* [Bioinformatics One-Liners](https://github.com/stephenturner/oneliners)

## Command Line Utilities (CLI)

#### Datamash

Datamash is a command line based program that allows you to produce statistics and work with data quickly from the command line. [More Here](http://www.gnu.org/software/datamash/).

__Install (mac w/ homebrew)__

`brew update && brew install datamash`

__Example Usage__

```bash
# sum the values in the first column
seq 10 | datamash sum 1
55
```
#### Parallel

Easily run commands in parallel.

__Install (mac w/ homebrew)__

`brew update && brew install parallel`

__Example Usage__

The example below demonstrates the ability of parallel to speed things up. The function `my_function()` is executed with the following arguments: `(1,a) (2,a) (3,a) (1,b) (2,b) (3,b)`, in both a parallel and non-parallel fashion. The `time()` function will output the amount of time taken to finish for both cases. The parallel function should finish first.

```bash
my_function() {
echo "Args: $1 $2 - Executing my_function"
sleep 2
}
export -f my_function

# Run in Parallel
time(parallel my_function ::: 1 2 3 ::: a b)

# Run in a for loop [Not parallel]
time(for arg1 in 1 2 3; do
    for arg2 in a b; do
        my_function $arg1 $arg2
    done;
done;)
```