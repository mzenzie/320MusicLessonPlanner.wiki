## Detailed deployment instructions for administrators  


These steps will walk you through downloading and deploying the software. It assumes that you are working on the machine from which you will be deploying the live server.

1. Download the code.
   
   There are several options for downloading the code: 
   + If you like to gamble, you can clone the current github repository. 
   + If you want a version that is guaranteed to compile, download the zip file for the latest release and unzip it on your computer.

2. Once you have downloaded the code, navigate to the directory containing the code and follow the installation instructions. A basic form of these instructions can be found in the [README.md](https://github.com/mzenzie/320MusicLessonPlanner/blob/master/README.md) file. More detailed instructions are available [here]().

3. In order to use the python update tool, you will need to [install pip](https://pip.pypa.io/en/latest/installing.html) (using your distro-specific package manager) and python-dev (also called python-devel in some distros).

4. After installing pip, install twisted with the command "sudo pip install twisted". This will install the prerequisites for twisted, along with twisted itself.