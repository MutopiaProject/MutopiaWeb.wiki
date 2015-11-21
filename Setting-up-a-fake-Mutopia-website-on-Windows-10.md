# Overview #

These steps will guide you through installing an Apache server and a local (fake) Mutopia website.  Basic familiarity with Windows and command prompt is assumed.

# Install Apache HTTP Server #
## Download and Install Files ##

If you have the ability to compile C source code, you can go to [the Apache HTTP Server download page](https://httpd.apache.org/download.cgi) and download the source there.  However, there are several sites that will provide a binary install for Window.  I will be using [Apache Haus](http://www.apachehaus.com/cgi-bin/download.plx).

* Download the binary appropriate for your machine.

* You will need the Visual C++ Redistributable for Visual Studio 2008 if you don't already have it.  You can download and install it from [this Microsoft link](http://www.microsoft.com/downloads/en/details.aspx?FamilyID=A5C84275-3B97-4AB7-A40D-3802B2AF5FC2).

* Unzip the Apache HTTP Server file `Apache24` into the root folder, that is, `C:\Apache24\`.  If you unzip it somewhere else, be sure to change all the references in `httpd.conf`.

## Test and Configure ##

* Get to a command prompt and `cd` to the `Apache24\bin` folder.  Type `httpd` to run the HTTP Server.

If you get errors (and you probably will on Windows 10) we will deal with them next.

* If your error messages include this text, `could not bind to address 0.0.0.0:80`, then something (maybe the OS kernel) is already on port 80.

