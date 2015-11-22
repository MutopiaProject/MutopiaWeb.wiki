#Overview
This was done on Ubuntu 14.04.3 LTS and I describe it in two sections; the first is a short bit about installing an `Apache2` server on Ubuntu and the second is about creating a fake site on your local machine that looks and acts like the MutopiaProject website. The `Apache2` install is short since it is described in detail elsewhere.

You will need root access (be in the `sudo` group) on your machine.

##Just the server
These details can be found in more detail in the [Ubuntu Server Guide](https://help.ubuntu.com/lts/serverguide/httpd.html).

As you might guess, the first step is the actual apache2 installation.
```bash
sudo apt-get install apache2
```

After the installation, verify that you have at least the CGI daemon and the rewrite mod.
```bash
ls /etc/apache2/mods-enabled
```
If you don't see the files `cgid.*` and `rewrite.*` you will need to enable them.
```bash
sudo a2enmod rewrite
sudo a2enmod cgid
```
To verify a basic installation:
```bash
cd /etc/apache2/sites-available
sudo a2ensite 000-default
sudo service apache2 restart
```
You should now see a default Apache message in your browser when you go to `localhost`.

##FakeMutopia
You have many options now. You could either continue testing with a default site or you could create a virtual host with a more specific name. A virtual host is the way to go if you are already running a site from your machine or you just want to keep the MutopiaProject stuff separate.

If you are going to run this in the default location, do yourself a favor and setup a folder aside from the default apache2 site. The first thing to do is replicate the default site so that we can make sure it works before creating the new stuff.
```bash
cd /etc/apache2/sites-available
sudo cp 000-default.conf mydefault.conf
cd ..
sudo a2dissite 000-default
sudo a2ensite mydefault
```
If you were to open up the browser to `localhost` you should see the same default message because we haven't made any edits to the configuration. With your favorite command line editor edit your default site configuration file, `/etc/apache2/sites-available/mydefault.conf and make these edits:
* set `ServerAdmin` to your email address
* set `DocumentRoot` to a folder where you will put the site, `/var/www/fake-mutopia`
* set `ScriptAlias` to the folder where the CGI files will be, `/var/www/fake-mutopia/cgibin`
* make sure Apache has access to the cgibin folder by adding a `Directory` directive:
```bash
<Directory /var/www/fake-mutopia/cgibin>
    Options +ExecCGI
    Require all granted
    AddHandler cgi-script .cgi
</Directory>
```
Your finished file should look something like this.
```bash
<VirtualHost *:80>
	ServerAdmin glenl.glx@gmail.com
	DocumentRoot /var/www/fake-mutopia
	ScriptAlias /cgi-bin/ /var/www/fake-mutopia/cgibin/
	<Directory /var/www/fake-mutopia/cgibin>
		Options +ExecCGI
		Require all granted
		AddHandler cgi-script .cgi
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/mu-error.log
	CustomLog ${APACHE_LOG_DIR}/mu-access.log combined
</VirtualHost>
```
If you were to restart Apache2 you would now get an error because you've told Apache2 to look elsewhere. To fix this and create a quick test:
```bash
cd /var/www
sudo mkdir fake-mutopia
cd fake-mutopia
sudo cat >index.html
<html>
<body>
<p>This is only a test.</p>
</body>
</html>
^d
sudo service apache2 restart
```
Now take your browser to `localhost` and you should see your test sentence.

###Using a virtual host to make something other than localhost
Follow the instructions here if you want to create a virtual host on your machine pointing to your test web site. This is handy if you are using `localhost` for some other purpose. Apache2 comes with virtual host capability by default and it is possible to serve several virtual hosts.

First decide on a name and add it as an alias to your localhost in `etc/hosts`. `localhost` should be first in this file and your new name should be added after that. After editing,
```bash
127.0.0.1	localhost
127.0.0.1	www.fake-mutopia.org
#...
```
All that is left to do is edit your site configuration and add this name as `ServerName` and restart your server.
```bash
$ vi mydefault.conf
# ... add ServerName just above ServerAdmin
$ grep fake-mutopia mydefault.conf
	ServerName fake-mutopia.org
	DocumentRoot /var/www/fake-mutopia
	ScriptAlias /cgi-bin/ /var/www/fake-mutopia/cgibin/
	<Directory /var/www/fake-mutopia/cgibin>
$ sudo service apache2 restart
```
Note that we added it without the `www` prefix. This will allow us to use the bare name for locating the website. Taking your browser to `fake-mutopia.org` or `www.fake-mutopia.org` should display your test page.

See [this wiki entry](https://github.com/MutopiaProject/MutopiaWeb/wiki/Populating-a-fake-website) to build a small archive for testing.