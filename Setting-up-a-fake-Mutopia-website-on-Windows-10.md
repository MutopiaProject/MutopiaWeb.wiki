# Overview 

These steps will guide you through installing an Apache server and a local (fake) Mutopia website.  Basic familiarity with Windows and command prompt is assumed.

# Install Apache HTTP Server 

## Download and Install Files

If you have the ability to compile C source code, you can go to [the Apache HTTP Server download page](https://httpd.apache.org/download.cgi) and download the source there.  However, there are several sites that will provide a binary install for Window.  I will be using [Apache Haus](http://www.apachehaus.com/cgi-bin/download.plx).

- Download the binary appropriate for your machine.

- You will need the Visual C++ Redistributable for Visual Studio 2008 if you don't already have it.  You can download and install it from [this Microsoft link](http://www.microsoft.com/downloads/en/details.aspx?FamilyID=A5C84275-3B97-4AB7-A40D-3802B2AF5FC2).

- Unzip the Apache HTTP Server file `Apache24` into the root folder, that is, `C:\Apache24\`.  If you unzip it somewhere else, be sure to change `Define SRVROOT "/Apache24"` in `conf\httpd.conf`.

## Test and Configure 

### Start the Server 

- Get to a command prompt and `cd` to the `Apache24\bin` folder.  Type `httpd` to run the HTTP Server.

If you get a message from Windows Firewall about letting httpd.exe through, allow it.

If you get errors (and you probably will on Windows 10) we will deal with them next.  If not, skip to *Display the Test Web Page*

If your error messages include this text, `could not bind to address 0.0.0.0:80`, then something (maybe the OS kernel) is already on port 80.  To change the port that the HTTP server run on, skip to *Change Port 80 in the Configuration File*.  To free up port 80, continue here.

It should be noted that Windows 10 uses port 80 to do web searches, so if you want to keep this ability, change the port number in your configuration file instead.

### Free Up Port 80 

- Go to a command prompt and type `netstat -ao | more`.  You can type `Ctrl-C` to stop `more`.

You will probably see `0.0.0.0:80` in the Local Address column.  Scan over to the PID column and note the number there.

- Start the Task Manager (right-click the Taskbar).

- In Windows 10, click the Details tab.  In other Windows OSs, navigate to the Processes tab and, if necessary, click `View > Select Columns…` to ensure “PID (Process Identifier)” is checked. You can now locate the PID you noted above. The description and properties should help you determine which application is using the port.  

If you recognise the application and you're confident that you don't need it, stop it (for instance, if it's a service) or uninstall it.  If the description column in the Task Manager is `NT Kernel & Services`, do *not* stop the process.  If you don't recognise the application or you are unsure in any way, change the port of your HTTP server, as described below.  Otherwise, go to *Display the Test Web Page*.

### Change Port 80 in the Configuration File 

First, let's find an open port.

- Go to a command prompt and type `netstat -ao | more`.  You can use Ctrl-C to stop `more`.

We want to use a port we do *not* see in this list.  Ports 81, 8000, 8080, and 8081 are good choices.  Let's assume port 8000 is free.

- Go to `Apache24/conf` and edit `httpd.conf` with your favorite text editor (Notepad is fine).  Change `Listen 80` to `Listen 8000` and `ServerName localhost:80` to `ServerName localhost:8000`.  Save the file.

Now try starting the HTTP server again.

### Display the Test Web Page 

- Start your favorite web browser.  

- If you haven't changed the port, type `http://localhost` in the address bar. If you have, type `http://localhost:8000` if you're using port 8000.

You should see the Apache Haus startup page.  The words `It Works!` will be displayed prominently. 

### Install the Server as a Service 

You probably want to run the HTTP server as a service.  This way you don't have to open a command prompt to start `httpd`.

- Start a command prompt as the Administrator.
- `cd` to `Apache24/bin`
- Type `httpd -k install`

The install process will test your config file.  If you don't see any error messages, the install succeeded. 

## Apache Monitor 

The Apache Monitor is a little windows program that runs in your system tray. You can see quickly if the HTTP Server is running or not.  You can start and stop the server, or launch Windows Services (the service name is `Apache2.4`).

- To create a desktop shortcut, open `Apache24\bin` in File Explorer
- Right-click on the ApacheMonitor.exe file and Send to Desktop

You may want to have Apache Monitor start every time the system starts.

- Right-click on the Start button.  Select Run.
- Type `shell:startup`.  This will start a File Explorer in your Startup folder.
- Drag and drop, or create, a shortcut to ApacheMonitor.exe.

# Creating a Local (Fake) Mutopia Website #

We will now create a virtual host that the fake Mutopia website will reside in.  To do this we will change several configuration files.  You will probably need to launch your favorite text editor (Notepad works fine) as Administrator.

## Configuration Files 

First, we'll need a place to put the virtual hosts.  There isn't a good predefined place to put them, so I recommend creating a top-level folder called `C:\vhosts`.  You can put virtual hosts anywhere, but be careful about access permissions and spaces in the path name.

- Create a subfolder inside `C:\vhosts` called `fake-mutopia`.
- Open `C:\WINDOWS\system32\drivers\etc\hosts` in a text editor.  Add the line `127.0.0.1    fake-mutopia` to the end.  Save and close.
- Open the main Apache configuration file, `httpd.conf`, in a text editor. It's in the Apache conf folder, for instance, `C:\Apache24\conf\httpd.conf`.
- `Ctrl-F` and find the text `Virtual hosts`, around line 500.  Under it is a line that is commented out: `#Include conf/extra/httpd-vhosts.conf`.  Remove the `#`.  Save and close.
- Open `httpd-vhosts.conf` in a text editor.  It's usually in `C:\Apache24\conf\extra`.
- There's a blank line around line 15, after all the comments (lines that start with `#`).  Add these lines there:

```html
<Directory C:/vhosts>
	Options Indexes FollowSymLinks
	AllowOverride All
	Require all granted
</Directory>

```

(Note that `C:/vhosts` should be wherever you are creating your virtual host folders.)

- Find these comments, around line 30:

```
# NOTE 
# First Virtual Host MUST be a shallow duplicate of the main host 
# in httpd.conf. It will become the default host. Any request coming
# in that does not match any other VirtualHost's ServerName will be
# served by this host.
```

- Remove the text between the `<VirtualHost>` tags (four lines or so) and replace them with this:

```html
<VirtualHost _default_:8000>
	DocumentRoot "${SRVROOT}/htdocs"
	ServerName localhost:8000
</VirtualHost>
```

(Two notes: first, `8000` should be the port you configured for your HTTP Server.  Second, this relies on `httpd.conf` having defined a variable `SRVROOT`, which it will have unless you've changed it.  If so, remove `${SRVROOT}` and replace it will the full path to `htdocs`, with forward slashes.)

- At the bottom of the file, add:

```html
<VirtualHost *:8000>
    ServerAdmin your@email.com
    DocumentRoot c:/vhosts/fake-mutopia
    ServerName fake-mutopia
    ScriptAlias /cgibin/ c:/vhosts/fake-mutopia/cgibin/
	
    <Directory c:/vhosts/fake-mutopia/cgibin>
        Options +ExecCGI
        Require all granted
        AddHandler cgi-script .cgi
    </Directory>
	
    ErrorLog logs/mu-error.log
    CustomLog logs/mu-access.log common
</VirtualHost>
```

(Note that `8000` should be the port and `c:/vhosts/` should be the path to your virtual hosts.)

- Save and close the file.
- Stop the HTTP Server if it's running (double-click on the ApacheMonitor icon in the systray).
- To check that the virtual host config file is correct, go to a command prompt, `cd` to `Apache\bin` and type `httpd -S`.  If you don't see any errors, the config file is good.

## Testing the Virtual Host

Everything should be fine at this point, but if you want to check that your virtual host is working before you download all the Mutopia files, do this:

- Start the HTTP Server.
- Copy the following text (or make up your own) and save it to `C:\vhosts\fake-mutopia\index.html`.

```html
<html>
<head>
<title>Fake-Mutopia</title>
</head>
<body>
<h1>It Works</h1>
This is virtual host fake-mutopia
</body>
</html>
```

- Start your favorite web browser and in the address bar type `http://fake-mutopia` if you are using port 80 or `http://fake-mutopia:8000` if you are using port 8000.  You should see `It Works`.