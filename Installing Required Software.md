The short script below will install all the necessary software required for this course. It relies on [[Homebrew|http://brew.sh]] and [[Homebrew Cask|http://caskroom.io/]].

```shell
#!bin/bash

# This script install the required software!

# Install Homebrew
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
brew tap homebrew/science

# Sequence Analysis
brew install --devel samtools
brew install seqtk
brew install bwa

# wget
brew install wget

# Homebrew Cask
brew install caskroom/cask/brew-cask

# Atom
brew cask install atom --appdir=/Applications

# ql markdown
brew cask install qlmarkdown

# R + Rstudio
brew install R
brew cask install rstudio --appdir=/Applications
```
Homebrew cask allows you to install regular applications and libraries from the command line very easily.

