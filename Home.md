Here are your instructions for:

* [Installing Docker](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/_new#installing-docker)

* [Accessing the BEAGLE-Docker image](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/_new#accessing-the-beagle-docker-image)

* [Running BEAGLE using Docker](https://github.com/jacopo-chevallard/BEAGLE-general/wiki/_new#running-beagle-using-docker)

If you're not sure what Docker is/does then I would refer you to the [website](https://www.docker.com/) but for our purposes, it allows one person to build BEAGLE within any operating system with all of its dependencies and distribute that version for people to run on whatever operating system they choose.  WARNING - this is not a build for running on computer clusters.

For Linux BEAGLE will run as if it were running natively, with no loss of speed.  However, on Mac or Windows you will be running BEAGLE via a virtual machine with some loss of speed.

### Installing Docker

The instructions for installing Docker are very good and you can find them for Mac [here](https://docs.docker.com/mac/), Linux [here](https://docs.docker.com/linux/) and Windows [here](https://docs.docker.com/windows/).

If you are installing on Linux, you will be installing Docker in it's simple form but if you are installing on Mac or Windows you will be installing the Docker-toolbox.

**For Mac and Windows** Although the Docker-toolbox is meant to include Virtualbox, I would highly recommend installing the newest version [here](https://www.virtualbox.org/) as it will give you access to the VirtualBox GUI (accessible through the Applications folder on mac) that is by far the easiest way for setting the base memory of the virtual machine that you run BEAGLE on.

### Accessing the BEAGLE-Docker image

We will be using Docker-HUB to distribute the BEAGLE image via a private repository.  Once you have been given access to this repository you can download the image with the commands:
```
docker login
docker pull eclake/beagle
```

### Running BEAGLE using Docker

For the first two steps are for Mac and Windows only and are concerned with setting up the virtual machine that will run BEAGLE.  Do these two steps before starting up a Docker terminal, or if you've just checked your installation by running the hello_world image, then power off the docker machine now using
```
docker-machine stop default
```

**Increasing the memory of your Virtual machine (Mac and Windows only)**

The default machine will be set up with quite a small amount of memory and this will have to be increased to be able to run BEAGLE. You can do this while the machine is powered off from the Virtualbox GUI.

Click on the machine 'default' to highlighted it and choose 'settings' from the top menu.

Choose 'system' and increase the base memory to as high as is highlighted in green.

NOTE: if BEAGLE crashes with a SEGFAULT error, the first thing to check is if the base memory of the virtual machine is high enough.

**Giving Docker access to the files required for running BEAGLE (Mac and Windows only)**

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

**Setting BEAGLE environment variables**

You will require a file listing the environment variables (env.list) that need to be set to run BEAGLE, you can download it from this repository.  No changes to paths necessary.

If you're working on Mac or windows and have powered off the docker machine, power it on now with 
```
docker-machine start default
```

**Running BEAGLE**

Once this is all set up and you have downloaded the image, set up your template files etc., you can run BEAGLE using the following command issued from a Docker terminal (remember to set beagle_mode and the file names and paths to your own values):

```
docker run --rm -it -v /Path/to/your/BEAGLE_workdir:/BEAGLE_virtual_workdir --env-file env.list eclake/beagle beagle_mode /BEAGLE_virtual_workdir/params/name_of_parameter_file.param
```

where:

* beagle_mode is an integer, 1, 2, or 3 depending on the mode of use - refer to BEAGLE instructions. 

* /BEAGLE_virtual_workdir/params/name_of_parameter_file.param is the path to the parameter file that Docker 'sees' (not the path on your host machine) and is set when mounting your BEAGLE_workdir to /BEAGLE_virtual_workdir with "-v /Path/to/your/BEAGLE_workdir:/BEAGLE_virtual_workdir".

* eclake/beagle is the name of the BEAGLE docker image


