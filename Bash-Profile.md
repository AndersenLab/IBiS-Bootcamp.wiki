Your bash profile is a file that is run every time you open a new terminal window. It can be used to store specialized settings, shortcuts, functions for common tasks, and more.

## Getting Started

To begin, you will need to edit a file in your home directory (the directory you are in when you first open the terminal or type `cd`). This can be done using [ATOM](atom.io) with shell extensions installed or using a terminal based text editor like `nano`. See the [[software|Software#ATOM]] page for more details.

To edit your bash profile, go to your home directory by opening a new terminal window or typing `cd`. Then type `atom .bash_profile`

## An Example Bash Profile

An example of a bash profile is available [here](https://github.com/AndersenLab/IBiS-Bootcamp/blob/master/resources/example_bash_profile.sh).

Below is a breakdown of some of the elements within this file and what they do.

```shell
echo "Bash Profile Loaded"
```
This will print `Bash Profile Loaded` to  let you know that your profile was loaded.

```shell
# Use icon
export PS1="\w 🍔  "
```

This will add an icon to the terminal prompt, making it easier to spot.

```shell
# Refresh
alias refresh="source ~/.bash_profile"
alias dbx="cd ~/Dropbox/"
```

An `alias` will act as a shortcut, allowing you to assign a name to a command.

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
}
```

This is a function that will create a new project [[directory structure|Organizing files for data analysis]] by typing in something like `new_project chip-seq-analysis`.