One may be in the position of needing to run BEAGLE in a unix environment where root access is unavailable to the user (e.g. an HPC cluster), and thus where executing Docker containers is not possible (see [#21](../issues/21) for further discussion). In such a situation, [Singularity](https://sylabs.io/guides/latest/user-guide/) is a useful alternative. Singularity is widely-available in scientific computing environments, and its development has emphasized [interoperability with Docker containers](https://sylabs.io/guides/3.7/user-guide/singularity_and_docker.html). Here is a quick working example which should allow you to run BEAGLE using Singularity, tested on at least two different clusters as of 2020-11-30:
1. First, we'll use a machine on which we have root access (e.g. our laptop; the local development environment) to construct a Singularity image that can be run without root access. To do so, we need to write a simple Singularity spec file that we'll build the image from. Here is where you can specify the BEAGLE version to pull from Docker Hub, and where you'll define the environment variables relative to the virtual work directory that BEAGLE will try to look for when it is invoked. Here is a working example of such a file; just write this to a text document (e.g. here referred to as `my_singularity_specfile.spec`) which we'll point Singularity to in the next step:
```
Bootstrap: docker
From: beagletool/beagle:0.19.9

%environment
    BEAGLE_TEMPLATES=/BEAGLE_virtual_workdir/templates
    BEAGLE_FILTERS=/BEAGLE_virtual_workdir/filters
    BEAGLE_DATA=/BEAGLE_virtual_workdir/data
    BEAGLE_SF_CHE=/BEAGLE_virtual_workdir/sf_che
    BEAGLE_RESULTS=/BEAGLE_virtual_workdir/results
    BEAGLE_DUST=/BEAGLE_virtual_workdir/dust
    BEAGLE_PARAM_DIR=/BEAGLE_virtual_workdir/params
    FILTERS=/BEAGLE_virtual_workdir/filters/FILTERBIN.RES
    export BEAGLE_TEMPLATES
    export BEAGLE_FILTERS
    export BEAGLE_DATA
    export BEAGLE_SF_CHE
    export BEAGLE_RESULTS
    export BEAGLE_DUST
    export BEAGLE_PARAM_DIR
    export FILTERS
```
2. Next, we'll need to locally build the Singularity image from this spec file. Again, this can be done on a linux or mac box that you have root access to (though on mac, you *may* need to be logged in to a free account on Sylabs Cloud to conduct a remote build if you're using the early [Singularity desktop beta](https://sylabs.io/singularity-desktop-macos/)). The command on mac would then be `singularity build --remote my_singularity_image.simg my_singularity_specfile.spec` (on linux you should be able to omit `--remote` if you use sudo). This will yield a binary file title `my_singularity_image.simg` which is all you need to run BEAGLE as an unprivileged user in any linux environment!
3. Finally, simply transfer your newly made Singularity image file to the remote environment you want to run it in; and with a compatible version of Singularity installed and loaded into your path, calling BEAGLE should be as simple as slightly translating the normal Docker run call: e.g. `singularity run -B /realpath/to/my/beagle_workdir/:/BEAGLE_virtual_workdir my_beagle_singularity_image.simg --parameter-file /BEAGLE_virtual_workdir/params/my_param_file.param --fit` to run a fit with parameters specified in `params/my_param_file.param` (no sudo required) 🎉

Feel free to reach out by reviving the discussion on [issue #21](../issues/21) if you encounter any issues following these instructions in your environment!