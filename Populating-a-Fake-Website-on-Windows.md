# Overview

In order to test the look of the MutopiaProject website, you will first have to [create a fake website on your local machine](https://github.com/MutopiaProject/MutopiaWeb/wiki/Setting-up-a-fake-Mutopia-website-on-Windows-10) and then you will have to populate it with all of the web site code and a subset of the archive.  This is done with a series of scripts and programs that build the HTML and folders needed.

## Prerequisites

You will need:

- To clone the MutopiaWeb GitHub project to your desktop
- A Java JDK installed and working on the command line
- Perl installed and working on the command line
- Gradle installed, or use `MutopiaWeb\mpcore\gradlew.bat`
- A working knowledge of the command line and batch files

## Install the Java JDK

## Install Gradle

## Install Perl

Strawberry Perl

## The scripts

Before we populate the data portion of the website you will need compile the Java code that does the publishing work. 

### The Perl scripts

Build the Perl scripts by following the instructions in [`src/README`](https://github.com/MutopiaProject/MutopiaWeb/tree/master/src). I found that my Perl installation needed the `XML::XPath` module installed first.

- At the command prompt, type `cpan`
- At the CPAN prompt, type `install XML::XPath`
- Type `quit`

### The Java programs

The Java libraries and utilities are now located in a folder called `mpcore` and their build instructions are in [`mpcore/README`](https://github.com/MutopiaProject/MutopiaWeb/tree/master/mpcore). Note that the default Java build does not move files into their final location so you will have to do that manually.

- In File Explorer, go to `MutopiaWeb\mpcore\Mutopia\build`
- Press `Ctrl-A` or select all folders.
- Press `Ctrl-C` to copy
- Navigate up to the MutopiaWeb folder
- Press `Ctrl-V` to paste the folders

## A minimal archive
The full MutopiaProject website has almost 2000 published pieces but we only need a minimum of 25 to build a local working website. The MutopiaWeb project only contains the site code and not data so you will have to clone the main site to publish some pieces. Let's assume your clone is in `C:\Users\MyName\Mutopia`. First, let's set a convenient environment variable to point to that location and your MutopiaWeb location:

```cmd
setx MUTOPIA_BASE C:\Users\MyName\Mutopia
setx MUTOPIA_WEB C:\Users\MyName\MutopiaWeb
```
For these variables to be used, you must exit the command prompt and restart it.  In addition you want to set your path so the various utilities and scripts can be resolved, so add the following to the end of your user PATH variable:

```cmd
%MUTOPIA_WEB%\bin;%MUTOPIA_WEB%\UsefulScripts
```