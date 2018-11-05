## Requirements 

Anima scripts does not require many things. But here is a list of what is required:

* [Python](https://www.python.org) (>= 2.7): for most scripts, Python is required. Python 2 or 3 are supported though
  * numpy and pydicom are required for some scripts. `pip install numpy pydicom` should do the trick
* [Anima](https://github.com/Inria-Visages/Anima-Public): either built from source or the releases. Some scripts (e.g. in diffusion) require non public code that are in the releases but not the open-source code unless you have access to our repositories
* [Anima scripts data](https://team.inria.fr/visages/files/2018/09/Anima_Data.zip): data required for some scripts to work (brain extraction and diffusion scripts)
* A cluster with an [OAR](http://oar.imag.fr) scheduler for the atlasing scripts

## Anima scripts installation instructions

* Get the release of Anima scripts from the releases tab or clone the repository using `git clone https://github.com/Inria-Visages/Anima-Scripts-Public`
* Copy / paste the `example-config.txt` file in .anima/config.txt in your home folder
* Copy / paste the `configParser.sh` file inside the .anima folder in your home folder
* Unzip the data package in a folder of your choice
* Update the paths in your config file to match where Anima binaries are and where the additional data folder is (use full paths, no tilde)
  * `anima-scripts-public-root` should link to where you cloned this repository
  * `anima` should point to where you have the Anima executables
  * `extra-data-root` should point to where you have uncompressed the additional data

And you're all setup to go, you can now read about all scripts in the rest of the [wiki](https://github.com/Inria-Visages/Anima-Scripts-Public/wiki)