Developing a standard directory structure for computational projects is good practice. A few things you may consider incorporating:


* __Readme__ - In the root directory and sub-directories describing the project, files, and analysis.
* __Raw Data Directory__ - A raw data directory should be used for storing data as you initially receive it (e.g. raw sequence data).
* __Run.sh__ - If it does not take too long to run the analysis within your project, a bash script that runs the entirety of the analysis (from raw data to plots and statistics) can be put in the root. 
* __Processed Data__ - A data directory of processed data to be used for analysis and plotting. Scripts will process Raw data to processed data.
* __Scripts__ - A folder containing any and all scripts you will be using.

### Example Directory Structure

* Readme.md
* __Data/__
    * __Raw/__
    * __Processed/__
* __Scripts/__
* __Results/__

### Further Resources

* [[Folder Structure for Data Analysis|http://r-dir.com/blog/2013/11/folder-structure-for-data-analysis.html]]