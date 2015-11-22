# Overview

In order to test the look of the MutopiaProject website, you will first have to [create a fake website on your local machine](https://github.com/MutopiaProject/MutopiaWeb/wiki/Setting-up-a-fake-Mutopia-website-on-Windows-10) and then you will have to populate it with all of the web site code and a subset of the archive.  This is done with a series of scripts and programs that build the HTML and folders needed.

## Prerequisites

You will need:

- To clone the MutopiaWeb GitHub project to your desktop
- A Java JDK installed and working on the command line
- Perl installed and working on the command line
- A working knowledge of the command line and batch files

## Install the Java JDK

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

The Java libraries and utilities are now located in a folder called `mpcore` and their build instructions are in [`mpcore/README`](https://github.com/MutopiaProject/MutopiaWeb/tree/master/mpcore). Note that the default java build does not move files into their final location so you will have to do that manually.