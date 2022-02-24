# Setup Instructions
Please follow one of the two methods of getting Jupyter Notebooks up and running and make sure you can open the Python Notebooks before coming to the workshop.

## Getting Jupyter Notebooks Up and Running
### Option 1: Using Jupyter Notebooks through Google Colab (Preferred)

1. With a Google account head to [Google Colab](https://colab.research.google.com/) and sign in.
2. Head to the GitHub tab and enter the repository URL: https://github.com/akapl0/PML_Web_scraping.
3. Choose the appropriate repository in the Dropdown menu (`PML_Web_scraping`) and it should automatically choose the `main` branch.
4. Click on the `Intro_to_Python_for_R_Users_Skeleton.ipynb` file to open it in Google Colab. This will simply pull the Python notebook from GitHub, but you are unable to save any changes. To be able to do so, create a copy of the file by clicking `File -> Save a copy in Drive` in the menu bar.
5. Now open the second notebook file `Scraper_Skeleton.ipynb` by clicking `File -> Open notebook and following the same procedure as in step 4 to save a copy in Drive.
6. That's all you need to do for now, but feel free to play around more if you want to.

### Option 2: Installing Jupyter Notebooks through Anaconda

1. Download the Anaconda distribution of Python 3 from
the [Anaconda](https://www.anaconda.com/products/individual#Downloads) site and follow the installation instructions for your system. (Make sure you install Python 3). We'll use this distribution of Python because it comes with many of the standard scientific computing packages pre-installed.
2. Launch Jupyter Notebook. You can do this in two ways:
    - Open the newly installed "Anaconda Navigator" and launch Jupyter Notebook from there
    - Open your command line and run `jupyter notebook`
3. Once Jupyter is running, you'll be able to access Jupyter by opening your browser and going to http://localhost:8888/.
4. You can either install the required Python packages as we go along or import them using a `requirements.txt` file with the following content:
```
beautifulsoup4>=4.6.0
python-dateutil>=2.6.1
requests>=2.18.4
```

## Setup Notebooks for Workshop

1. Download/Clone this repository from Github and save it in a convenient location on your computer.
2. Finally, from within Jupyter, browse to the location where you saved this repository in Step 1 and make sure you can open an `.ipynb` notebook.