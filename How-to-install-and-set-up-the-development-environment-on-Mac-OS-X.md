The following steps describe how to install and set up environment on Mac OS X.

### 1. Installing Google Chrome

- Run Safari.
- Access "http://www.google.com/chrome/" from Safari.
![Access the Chrome download link from Safari](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.12.34.png)
- Click the "Download now" button.
- Click the "Accept and Install" button.
![Click the Accept and Install button](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.14.50.png)
- Click the "googlechrome.dmg" from the Download icon at Dock.
![Click googlechrome.dmg](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.16.54.png)
- Drag the Chrome icon to the Application folder to install Google Chrome.
![Drag the Chrome icon to the Application folder to begin installation.](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.18.33.png)

### 2. Run Google Chrome

- Click on the Chrome icon to run Google Chrome.
![Click on the Chrome icon to run Google Chrome](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.20.55.png)
- Chrome will ask you with a prompt whether or not to set Google Chrome as your default browser. If you want to leave Safari as your default browser, uncheck "Set Google Chrome as your default browser".
![Choose your default browser](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.22.29.png)

### 3. Installing development tools and Sever modules

- Installing Git Client
Run a terminal from clicking "LaunchPad->Others->Terminal".
Enter "git" at the terminal prompt. If git is not installed, it will prompt you to install the development tool. Click "Install" at the prompt dialog.
![](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.39.44.png)
![Click "Install" at the prompt dialog](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.39.25.png)

- Github Configuration
If you do not have a Github account, access "https://github.com/" form the browser. Make sure you prepare an email address to register a new account on Github.
![Access "https://github.com/"](https://github.com/tomtell/images/blob/5c9a8c82a76e9fc7f812cf4deec90e6d55785ddd/Screen%20Shot%202015-06-05%20at%2011.49.14.png)

- Forking project repositories to your Github account
Go to "https://github.com/sosik/". Click the link to the "registries" repository.
![](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.52.55.png)
Click the "Fork" icon on the top right corner of the page and copy sosic/registries to your account.
![Click the Fork icon](https://github.com/tomtell/images/blob/master/Screen%20Shot%202015-06-05%20at%2011.54.26.png)
The same steps are applied to copy the customers' data; i.e. registries-data-szh and so forth.
On each of your forked repository page, you will see "HTTPS clone URL" on the right. Copy this URL.

* Core repository https://github.com/sosik/registries
* SVF repository  https://github.com/sosik/registries-data-svf
* SZH repository  https://github.com/sosik/registries-data-szh

- Cloning the repositories to your local disk.
Now return to the terminal and set up your work space. Typically, you can create a folder such as "development" below your default root folder. cd to the development folder and type "git clone " followed by the URL copied from the repository page; i.e. Command + v if you have copied from the previous page.

- Now access "http://nodejs.org" from Chrome to install Node.js.

- After successful installation of Node.js, run the following command from the terminal to install bower.
```
  sudo npm install -g bower
```
- Now execute the following command from the terminal.
```
  bower install
```
- Install a Grunt client by executing the following command from the terminal.
```
  sudo npm install -g grunt-cli
```
- Install Homebrew from the following URL on the browser.
```
  http://brew.sh
```
- Update the brew by executing the following command from the terminal.
```
  brew update
```
- Now install MongoDB by executing Homebrew from the terminal. Note OpenSSL must be required.
```
  brew install mongodb--with--openssl
```
- The next step is create the data directory for the MongoDB. Execute the following command from the   
terminal
```
  mkdir -p /data/db
```
  Before running MongoDB for the first time, ensure that the user account running mongod had read and
  write permissions for the directory.

- Set up MongoDB service to run automatically at the system startup.

  Startup script (plist) template comes with the installation of MongoDB. Usually, installed at
  /user/local/Cellar/mongodb/{version number}/

  Hence, if the version of MongoDB installed is 3.0.3,  the plist file will be installed as follows:
```
  /user/local/Cellar/mongodb/3.0.3/homebrew.mxcl.mongodb.plist
```
  Edit the homebrew.mxl.mongodb.plist. (e.g. vim /user/local/Cellar/mongodb/3.0.3/homebrew.mxcl.mongodb.plist)
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>HardResourceLimits</key>
	<dict>
		<key>NumberOfFiles</key>
		<integer>4096</integer>
	</dict>
	<key>KeepAlive</key>
	<false/>
	<key>Label</key>
	<string>homebrew.mxcl.mongodb</string>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/local/Cellar/mongodb/3.0.3/bin/mongod</string>
		<string>--config</string>
		<string>/usr/local/etc/mongod.conf</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>SoftResourceLimits</key>
	<dict>
		<key>NumberOfFiles</key>
		<integer>4096</integer>
	</dict>
	<key>StandardErrorPath</key>
	<string>/usr/local/var/log/mongodb/output.log</string>
	<key>StandardOutPath</key>
	<string>/usr/local/var/log/mongodb/output.log</string>
	<key>WorkingDirectory</key>
	<string>/usr/local</string>
</dict>
</plist>
```

  Copy the above file to the following folder.
```
  /Library/LaunchAgents
```

  Restart the system. MongoDB should be running when the system is restarted.

- Alternately, you can run the Membery server and Portal server from the following bash scripts, given that the server modules are located at /Users/unionsoft/development/registries.
  
  Server
```
#!/bin/bash
cd /Users/unionsoft/development/registries
node build/server/server.js
```
  Portal
```
#!/bin/bash
cd /Users/unionsoft/development/registries
node build/server/portal.js

```