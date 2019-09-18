## Introduction
This page shows you how to setup AVAIN on your system.
First, you need to clone the repository and cd into it:
```
git clone https://github.com/DustinBorn/avain.git && cd avain
```
After that, you can either [use the available Dockerfile to create an AVAIN image](#Docker), [have the available install script install AVAIN automatically on your system](#Automated-Installation) or [install AVAIN manually](#Manual-Installation). Once you have setup AVAIN, you can invoke it within a shell by simply calling it like any other program (*the program name is all-lowercase*). For more information about calling and using AVAIN, see the [Usage](Usage) wiki page.<br>

**Note:** AVAIN was made to work on **Unix-based systems**, in particular macOS and Linux. AVAIN was tested to work as intended on macOS High Sierra, Kali Linux and Ubuntu. The automated installation script or AVAIN itself may not work properly on other, untested operating systems. In this case, feel free to open an issue.
<br><br>

## Docker
AVAIN comes with a Dockerfile. To build an AVAIN docker image, cd into the directory with AVAIN's Dockerfile and run:
```
docker build -t avain .
```
Then start a container with the new image like this:
```
docker run -it avain
```
When running the container, you are given a bash shell and are placed into AVAIN's working directory. From there, since everything is installed, you can go ahead and run AVAIN. Note that the image building process may take some time. Alternatively you can install AVAIN on your system directly, see below.


## Automated Installation

## Manual Installation