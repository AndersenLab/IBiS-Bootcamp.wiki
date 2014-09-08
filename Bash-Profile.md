Your bash profile is a file that is run every time you open a new terminal window. It can be used to store specialized settings, shortcuts, functions for common tasks, and more.

## Getting Started

To begin, you will need to edit a file in your home directory (the directory you are in when you first open the terminal or type `cd`). This can be done using [ATOM](atom.io) with shell extensions installed or using a terminal based text editor like `nano`. See the [[software|Software#ATOM]] page for more details.

To edit your bash profile, go to your home directory by opening a new terminal window or typing `cd`. Then type `atom .bash_profile`

----

## An Example Bash Profile

An example of a bash profile is available [here](https://github.com/AndersenLab/IBiS-Bootcamp/blob/master/resources/example_bash_profile.sh).

Below is a breakdown of some of the elements within this file and what they do.

----

```shell
echo "Bash Profile Loaded"
```
This will print `Bash Profile Loaded` to  let you know that your profile was loaded.

----

```shell
# Use icon
export PS1="\w 🍔  "
```

This will add an icon to the terminal prompt, making it easier to spot.

----

```shell
# Refresh
alias refresh="source ~/.bash_profile"
alias dbx="cd ~/Dropbox/"
```

An `alias` will act as a shortcut, allowing you to assign a name to a command.

----

```shell
# Create New Project and automatically set up directory.
new_project() {
    mkdir $1
    touch $1/Readme.md
    mkdir $1/Data
    mkdir $1/Data/Raw
    mkdir $1/Data/Processed
    mkdir $1/Scripts
    mkdir $1/Results
    cd $1
    git init
}
```

This is a function that will create a new project [[directory structure|Organizing files for data analysis]] by typing in something like `new_project chip-seq-analysis`.

----

```shell
# Open man page in preview.
function pman() {
    man -t ${1} | open -f -a /Applications/Preview.app
}
```

This will create a function for opening manual pages in preview as a pdf. Type `pman cd` to try it out!

----

```shell
# Extract any file
extract () {
   if [ -f $1 ] ; then
       case $1 in
        *.tar.bz2)      tar xvjf $1 ;;
        *.tar.gz)       tar xvzf $1 ;;
        *.tar.xz)       tar Jxvf $1 ;;
        *.bz2)          bunzip2 $1 ;;
        *.rar)          unrar x $1 ;;
        *.gz)           gunzip $1 ;;
        *.tar)          tar xvf $1 ;;
        *.tbz2)         tar xvjf $1 ;;
        *.tgz)          tar xvzf $1 ;;
        *.zip)          unzip $1 ;;
        *.Z)            uncompress $1 ;;
        *.7z)           7z x $1 ;;
        *)              echo "don't know how to extract '$1'..." ;;
       esac
   else
       echo "'$1' is not a valid file!"
   fi
}
```

This will create a general purpose function for extracting archives.
