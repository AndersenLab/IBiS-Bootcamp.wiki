Homebrew is a package manager for mac that makes installation of many command line tools and software used by bioinformaticians very easy.

[Homebrew Homepage](http://brew.sh/)

## Getting Started with Homebrew

1. Open a terminal window. Press `command + space` and type in "terminal" if you want a quick way to get to it.
2. Homebrew can be installed by typing the following command into a terminal window:

    ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"

3. Finally, you need to 'tap' `homebrew/science/` which is a collection of science-related software. Type:

    brew tap homebrew/science

4. Verify that things worked by installing __bwa__!

    brew install bwa

## Using homebrew

__Homebrew__ features a set of commands for installing, uninstalling, searching, and other tasks. Type `brew` to view all available commands. Some of the more important ones:

* `brew install <package name>` - for installing software
* `brew uninstall <package name>` - for uninstalling software
* `brew search <package name>` - for finding software. Search is __not__ [fuzzy](http://en.wikipedia.org/wiki/Approximate_string_matching).
* `brew upgrade <package name>` - for updating software.
* `brew update` - Updates the list of software that can be installed. This should be run every now and then as it will add new software packages.