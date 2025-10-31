The simplest way to run Beagle is to use its Dockerised version. Below you will find the instructions on how to install and setup Docker, and run Beagle through Docker. If you are interested in compiling Beagle on a computer cluster (for better performances and analyses of large data-sets), please get in touch with us! 

[edit 31st October 2025 - please be aware that many of these example parameter files need updating, please contact Emma and Jacopo (through the BEAGLE slack channel or via e-mail) and specify your fitting needs and we can make sure you are set up with the appropriate parameter file.  These will be updated in coming months to improve first usage experience with BEAGLE and this message will be removed.  In addition the automatic Docker build is currently not working and so the docker builds are not currently tracking BEAGLE development.  There are more up-to-date docker versions if you contact Emma (both arm64 and amd64).]

Here are your instructions for:

* [Installing Docker](#installing-docker)

* [Setting Docker](#setting-docker-mac-and-windows-only)

* [Launching Docker (if using Docker toolbox)](#launching-docker-if-using-docker-toolbox)

* [Downloading the BEAGLE-Docker image](#downloading-the-beagle-docker-image)

* [Downloading files required by BEAGLE](#downloading-files-required-by-beagle)

* [Checklist](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/Checklist)

* [Running BEAGLE](#running-beagle)

* [Post-processing BEAGLE results](#post-processing-beagle-results)

* [Adding new filter throughput curves](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/Adding-new-filters-throughput-curves)

* [Adding new filter throughput curves (for Beagle versions <= 0.15.x)](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/Adding-filters-to-FILTERBIN.RES-(Beagle-version-up-to-0.15.x))

* [Examples you can find in this repository to run yourself](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/The-examples-in-this-repository)

* [[Trying to run in an HPC environment? You can also run BEAGLE without root access and without Docker (using Singularity)|Running BEAGLE without root access (e.g. in an HPC environment)]]

**You can access the BEAGLE manual from this [Overleaf link](https://www.overleaf.com/read/wkhmzbcwmkqz)**

**Take a look at the shell and Python scripts in ``BEAGLE-general/scripts``**, you can use them to convert ASCII catalogues into FITS catalogues, create a new FITS catalogue from a subsample of objects of an existing catalogue, transferring Beagle results files among machines through rsync, etc...

If you're not sure what Docker is/does then I would refer you to the [website](https://www.docker.com/) but for our purposes, it allows one person to build BEAGLE within any operating system with all of its dependencies and distribute that version for people to run on whatever operating system they choose.  WARNING - this is not a build for running on computer clusters.

For Linux BEAGLE will run as if it were running natively, with no loss of speed.  However, on Mac or Windows you will be running BEAGLE via a virtual machine with some loss of speed.

## Installing Docker

There are instructions from here on for two different versions of Docker.  Docker platform and Docker toolbox.  Please be careful when reading these instructions as to which version you are installing!  Docker platform is the recommended version to download, it's much simpler to use and has a more streamlined workflow.

For Mac/Windows/Linux install [Docker Desktop](https://www.docker.com/products/docker-desktop).

## Setting Docker (Mac and Windows only)

### Increasing the memory of your Virtual machine

Click on whale icon in the top status bar.  Choose Preferences --> Resources and increase the memory on the bottom slider to a minimum of 8Gb (but 16 Gb is safer).

Click 'Apply & Restart'

NOTE: if BEAGLE crashes with a SEGFAULT error, the first thing to check is if the base memory of the virtual machine is high enough.

## Launching Docker

**Using Docker platform**

Launch Docker, a whale icon will appear on the status bar. By clicking on the icon you can see the Docker status, you should wait until you see ``Docker Desktop is running``. All following commands can then be launched from any terminal.

## Downloading the BEAGLE-Docker image

We will be using Docker-HUB to distribute the BEAGLE image via a public repository. You can download the image with the commands:
```
docker pull beagletool/beagle:vsn_number**

(e.g. docker pull beagletool/beagle:0.27.3)

** please check latest version number to use (see below)
```
0.26.0 is current version at time of writing this (22/03/2021) - please check for later versions on the [Beagle ChangeLog page](https://beagle.netlify.com/) or the [Docker Hub page](https://hub.docker.com/r/beagletool/beagle/tags/)

## Downloading files required by Beagle

- clone this repository, by running 
```
git clone https://github.com/jacopo-chevallard/BEAGLE-general.git
```
This command will create the ``BEAGLE-general`` folder in your current folder.

- set the Beagle environment variables, by using the ``Docker_env.list`` provided in the cloned repository, i.e. in ``BEAGLE-general/Docker_env.list``. No changes to paths are necessary.

- download the template SSPs (ask to the Beagle team for the link to the SSPs download), and put them into ``BEAGLE-general/templates``

- If using Beagle versions <= 0.15.x you need to create the binary file containing the photometric filter throughput curves. For this, follow the instructions [here](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/Adding-filters-to-FILTERBIN.RES-(Beagle-version-up-to-0.15.x)) to create the ``FILTERBIN.RES`` binary file.

## Running Beagle

**Before trying to run Beagle, please check our [checklist](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/Checklist).**

After the checklist, you can run BEAGLE **from a bash shell** using the following command (remember to set ``<beagle mode>`` to either ``--fit`` or ``--mock`` (see the manual) and the file names and paths to your own values):

```
docker run --rm -it -v /Path/to/your/BEAGLE_workdir:/BEAGLE_virtual_workdir --env-file Docker_env.list --user $(id -u):$(id -g) beagletool/beagle:vsn_number** --parameter-file /BEAGLE_virtual_workdir/params/<my parameter file> <beagle mode>

** for the version number see the comment above in section "Accessing the BEAGLE-Docker image"
```

where:

* ``<beagle_mode>`` is either ``--fit`` or ``--mock`` depending on the mode of use - refer to BEAGLE instructions. 

* ``/BEAGLE_virtual_workdir/params/<my parameter file>`` is the path to the parameter file that Docker 'sees' (not the path on your host machine) and is set when mounting your BEAGLE_workdir to /BEAGLE_virtual_workdir with "-v /Path/to/your/BEAGLE_workdir:/BEAGLE_virtual_workdir".

* ``--user $(id -u):$(id -g)`` guarantees that Docker is run using the same user/group in the current shell, thus avoiding the creation of folders and files owned by ``root`` and which are therefore not editable (see https://github.com/jacopo-chevallard/BEAGLE-general/issues/17) 

* ``beagletool/beagle`` is the name of the BEAGLE docker image

** NOTE: When running on linux ** one needs to run Docker with sudo.

## Post-processing Beagle results

To post-process Beagle results, e.g. make plots, create "summary catalogues", and much more, please refer to the [PyP-BEAGLE](https://github.com/jacopo-chevallard/PyP-BEAGLE) repository!