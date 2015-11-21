#Overview
In order to test the look of the MutopiaProject website, you will first have to create a [fake website on your local machine](https://github.com/MutopiaProject/MutopiaWeb/wiki/Adding-a-fake-Mutopia-site-to-your-linux-machine) and then you will have to populate it with all of the web site code and a subset of the archive.

*n.b., This is linux-centric as that is what I know and use. If you are developing using another OS please feel free to add a new section.*

##Prerequisites
You will need
 * a Java compiler and runtime.
 * perl, available by default on most linux machines.
 * some passing familiarity with the bash command line.
 * the apache2 server is installed and you have a virtual host pointing to `/var/www/fake-mutopia`

##The scripts
Before we populate the data portion of the website you will need compile the java code that does the publishing work. Build the perl scripts by following the instructions in [`src/README`](https://github.com/MutopiaProject/MutopiaWeb/tree/master/src). The java libraries and utilities are now located in a folder called `mpcore` and their build instructions are in [`mpcore/README`](https://github.com/MutopiaProject/MutopiaWeb/tree/master/mpcore). Note that the default java build does not move files into their final location so you will have to do that manually. The simple way is using `tar`,

```bash
(cd Mutopia/build/install/Mutopia; tar cf - .) | (cd ..; tar xf -)
```
If you are not a command-line linux user that might look like gibberish but it is simply using a standard archive utility, `tar`, to move a tree of files from one location to another.

##A minimal archive
The full MutopiaProject website has almost 2000 published pieces but we only need a minimum of 25 to build a local working website. The MutopiaWeb project only contains the site code and not data so you will have to clone the main site to publish some pieces.

##Putting it together
