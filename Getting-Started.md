Welcome to the R Data Analysis wiki! This guide will show you how to set up our data analysis pipeline for the condensation particle counter (CPC) sensor data (i.e. the sensor box data).

## Accessing data

The CPC data is stored in our data Dropbox--you can ask Scott for access to this. Once you have access, the folder is divided into subfolders for each particular date/location of data collected; navigate to the folder for the particular dataset you're interested in, and there should be a subfolder named 'RasPi Data.' Within this folder there should be a `.csv` file with the logged data; save this file to your computer.

## Software Setup

### Installing RStudio

Follow the link [here](https://rstudio.com/products/rstudio/download/) to download RStudio for your respective operating system.

### Setting up your data analysis environment

After installing RStudio, clone the repository and open it up in RStudio. Next, you'll need to install the packages used by the code (`ggplot2` and `sys`); you can install them by running the following in the RStudio console.
```
install.packages('ggplot2');
install.packages('sys');
```
After installing the requisite packages, you'll need to set up a folder for analysis; each dataset is given its own specific folder in this repo. If you're analyzing a new dataset, copy one of the existing analysis folders and rename it something relevant to the new dataset.

Within your new folder, you will need to set up your `.Renviron` file. This file is specific to each dataset your analyzing (it contains the metadata that will be different for each dataset. Create a new `.Renviron` file in your new folder using your favorite text editor, or edit the existing one if it's already there, and fill it out as follows:
```
data_filename="path_to_your_file.csv"
purifier_start_time="YYYY-MM-DDTHH:MM:SS"
```
This tells the script where to find the `.csv` containing the dataset (it's easiest to save it in your new folder, but don't check it in to Git), as well as the time the HEPA purifier was turned on in the room where the sensor was running--**this info should be in a file called something like "Deployment Notes.rtf" in the same subfolder the data came from.** As an example, your `.Renviron` could look like this:
```
data_filename="data.csv"
purifier_start_time="2020-02-027T11:40:00"
``` 

## Running the analysis scripts

Our R data analysis is contained in ![R Markdown](https://rmarkdown.rstudio.com/) (`.Rmd`) files. Within the folder you copied, there should be a file called `analysis.Rmd`. Open it up, click the dropdown next to the 'Run' button adn select 'Run All.' This will run all of the cells in the file and output the respective graphs!