The simplest way to run Beagle is to use its Dockerised version. Below you will find the instructions on how to install and setup Docker, and run Beagle through Docker. If you are interested in compiling Beagle on a computer cluster (for better performances and analyses of large data-sets), please get in touch with us! 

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

For Mac, versions 10.10.3 and above, install the Docker platform (in beta) from [here](https://www.docker.com/products/docker#/mac).

For minimum Windows requirements please check [here](https://www.docker.com/products/docker#/windows)

Otherwise install Docker toolbox [here](https://www.docker.com/products/docker-toolbox)

The instructions for installing Docker on Linux can be found [here](https://docs.docker.com/linux/).

**For Mac and Windows using Docker-toolbox** Although the Docker-toolbox is meant to include Virtualbox, I would highly recommend installing the newest version [here](https://www.virtualbox.org/) as it will give you access to the VirtualBox GUI (accessible through the Applications folder on mac) that is by far the easiest way for setting the base memory of the virtual machine that you run BEAGLE on.

## Setting Docker (Mac and Windows only)

### Increasing the memory of your Virtual machine

**Using Docker platform**

Click on whale icon in the top status bar.  Choose preferences and increase the memory on the bottom slider to a minimum of 6Gb.

Click 'Apply & Restart'

**Using Docker-Toolbox**

Perform these two steps before starting up a Docker terminal, or if you've just checked your installation by running the hello_world image, then power off the docker machine now using
```
docker-machine stop default
```

The default machine will be set up with quite a small amount of memory and this will have to be increased to be able to run BEAGLE. You can do this while the machine is powered off from the Virtualbox GUI.

Click on the machine 'default' to highlighted it and choose 'settings' from the top menu.

Choose 'system' and increase the base memory to as high as is highlighted in green.

NOTE: if BEAGLE crashes with a SEGFAULT error, the first thing to check is if the base memory of the virtual machine is high enough.

### Giving Docker access to the files required for running BEAGLE (Mac and Windows running Docker-Toolbox only)

You will be supplied with the files you need for running BEAGLE (stellar/dust/IGM templates, example parameter files etc.).  These will be kept on your host machine and the directory needs to be mounted when running BEAGLE.  The results will also be written to this folder. 

For Mac or Windows this means that you need to share folders (I would suggest the /Users/ folder for Mac) with the virtual machine, using this command:

```
VBoxManage sharedfolder add default -name home -hostpath /Users
```

'default' is the name of the virtual machine that is made by Docker when setting it up from the instructions on the website and needs to be changed if you rename this machine or make new virtual machines.

To run this command, the docker machine 'default' must be powered off before hand.  The easiest way is via the Virtualbox GUI, but can also be done with the command:

```
docker-machine stop default
```
After sharing your /Users directory with the virtual machine you can start the machine up again with: 

```
docker-machine start default
```

## Launching Docker

**Using Docker platform**

Start up Docker - all following commands can then be launched from any terminal.

**Using Docker toolbox**

If you setup the Docker toolbox, the simplest way to launch Docker is through the "Docker Terminal" that (on a Mac OS) you can find in Applications --> Docker ---> Docker Quickstart Terminal.

Once the Docker terminal has finished setting up the connection with Docker, you can move to the step below.

## Downloading the BEAGLE-Docker image

We will be using Docker-HUB to distribute the BEAGLE image via a public repository. You can download the image with the commands:
```
docker pull beagletool/beagle:vsn_number**

** please check latest version number to use (see below)
```
0.7.2 is current version at time of writing this (14/10/16) - please check for later versions on the [Beagle ChangeLog page](https://beagle.netlify.com/) or the [Docker Hub page](https://hub.docker.com/r/beagletool/beagle/tags/)

## Downloading files required by Beagle

- clone this repository, by running 
```
git clone https://github.com/jacopo-chevallard/BEAGLE-general.git
```
This command will create the ``BEAGLE-general`` folder in your current folder.

- set the Beagle environment variables, by using the ``env.list`` provided in the cloned repository, i.e. in ``BEAGLE-general/env.list``. No changes to paths are necessary.

- download the template SSPs (ask to the Beagle team for the link to the SSPs download), and put them into ``BEAGLE-general/templates``

- If using Beagle versions <= 0.15.x you need to create the binary file containing the photometric filter throughput curves. For this, follow the instructions [here](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/Adding-filters-to-FILTERBIN.RES-(Beagle-version-up-to-0.15.x)) to create the ``FILTERBIN.RES`` binary file.

## Running Beagle

**Before trying to run Beagle, please check our [checklist](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/Checklist).**

After the checklist, you can run BEAGLE **from a bash shell** using the following command. If you are using Docker-toolbox this command must be issued from a Docker terminal, otherwise it can be issued from any terminal (remember to set ``<beagle mode>`` to either ``--fit`` or ``--mock`` (see the manual) and the file names and paths to your own values):

```
docker run --rm -it -v /Path/to/your/BEAGLE_workdir:/BEAGLE_virtual_workdir --env-file env.list --user $(id -u):$(id -g) beagletool/beagle:vsn_number** --parameter-file /BEAGLE_virtual_workdir/params/<my parameter file> <beagle mode>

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