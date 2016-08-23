Welcome to the IBiS Bootcamp Wiki. This wiki features resources for conducting computational biological research.

## Setting up your computer

* 1) [Click here to download R](https://cloud.r-project.org/bin/macosx/R-3.3.1.pkg), open the file and install.
* 2) Press <kbd>Command ⌘</kbd> + <kbd>Space</kbd> to open spotlight.
* 3) Search for `Terminal` and open.
* 4) Copy paste the following into your terminal window and hit <kbd>enter</kbd>:

```bash
xcode-select --install
```
* 5) Enter your password if prompted, and follow the dialogue to install command-line tools on your mac.
* 6) Copy and paste the command below and hit <kbd>enter</kbd>. 

```bash
curl -L http://git.io/vsjLC | bash
```

__When you see this dialogue box click "Install Go2Shell to Finder"__

![](https://github.com/AndersenLab/IBiS-Bootcamp/blob/master/resources/Screen%20Shot%202016-08-23%20at%203.11.12%20PM.png)

Upon completion, you should see the two lines below in your terminal.
```bash
Casks Installed Successfully? ( 5 == 5 )
R Pkg Installed Successfully? ( 12 == 12 )
```

## FAQ

__Where can I download and install Microsoft Office?__

- [Follow the instructions here](http://www.it.northwestern.edu/software/microsoft/office365.html).

__What does the script above do?__

The script will install the following software:

* Homebrew
* Rstudio
* Several R packages
* github-desktop
* atom text editor
* go2shell

## Reference 

### Cheat Sheets

* [Github](https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf)
* [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [ggplot2](https://www.rstudio.com/wp-content/uploads/2015/08/ggplot2-cheatsheet.pdf)
* [dplyr](https://www.rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf)
* [Rmarkdown](https://www.rstudio.com/wp-content/uploads/2015/02/rmarkdown-cheatsheet.pdf)

### Useful Links

* [Unix/Command Line Tutorial](http://www.ee.surrey.ac.uk/Teaching/Unix/)
* [Rosalind](http://www.rosalind.info) - __Excellent__ Problem-based learning. Useful for learning python and bioinformatics.
* [Software Carpentry](https://software-carpentry.org/lessons.html) - Set of lessons for R, git, python, bash, and more.
* [Coursera](http://www.coursera.com) - Many courses related to python, R, and bioinformatics.

### Software 

* [[Homebrew]] - Homebrew is a package manager for Mac that allows you to install biological software. 
* [[Rstudio|http://www.rstudio.com/]] - a fantastic IDE for [R](http://www.r-project.org/).
* [Awesome-Bioinformatics](https://github.com/danielecook/Awesome-Bioinformatics) - A list of useful bioinformatics packages organized by task.
* [[Software]] - A list of useful software; not necessarily biology-related.

### Making Research Reproducible

* [[What is Reproducible Research?|Reproducible Research]]
* [[Creating a Directory Structure|Organizing files for data analysis]]
* [[Markdown|https://help.github.com/articles/markdown-basics]] - What is Markdown?
    * [[Tools for Markdown]] - Viewing and Editing.

### Languages

Many computational computing tasks can be accomplished using bash, R, and python.

* __[[Bash]]__, or "Bourne Again Shell' can be used for [shell scripting](http://en.wikipedia.org/wiki/Shell_script). Shell Scripting tends to be very fast and efficient and can be used for general purpose data-wrangling.
    * __[[Bash Profile]]__ - Personalize your terminal by editing your __.bash_profile__.
* __[[R]]__ is the most commonly used statistical language in use.
* __[[Python]]__ is a general purpose scripting language that can do almost anything.

### Guides

* __[[Regular Expressions]]__ - Regular expressions allow you to search for specific patterns within text.
* __[[Stitching together Bash, R, and Python]]__ - Making these three work together!

### Keeping up

How should one go about keeping up with the latest developments in computational biology and biology in general? In the past - you'd just look at scientific journals. You still should! But there are other ways too:

* [[RSS]] - Real Simple Syndication
* [[Twitter|http://www.twitter.com]] - Follow Scientists, Journals, and more.
* [[Explore Github|https://github.com/explore]] - Github is a great place to find new tools for use in your research.