## Development Environment
This web application was developed and tested using the Ubuntu Server 20.04.3 LTS (ARM64) operating system. 32 bit systems may run into issues when installing or running some of the packages below.

## Using the Software
* The landing page of the website displays a table that lists all the work orders and their details, such as completions and defects. From this home page, you can add more completions and defects to the table by clicking the plus button and filling out the form.
* The report tab at the top of the page will lead to a page to generate daily/weekly/monthly reports. Select the products, time frame, and stages that you want to be included in the report and press view. This will generate all of the charts and graphs for the stages that were selected.
* Under the settings tab, there are five different pages listed. Each of these displays a chart with the corresponding data, and a plus button to add new entries. Ex: products shows all of the available products to be chosen from. To add a new product to the inventory, you can click the plus button and fill out the form. 

## Needed Software Packages
To run this application after cloning the repository, you will need to install Node.js and npm (Node Package Manager).<br>
### Node.js & NPM Install
Node.js and npm will be responsible for running the web and database server and installing the necessary package dependencies. This method installs Node.js using the nvm or Node Version Manager. Nvm will allow you to install any version of Node that you want. In this case, we will install the most recent LTS or long-term support version.
* **Linux:**<br>
```
sudo apt update

#gets the most recent version of the installation script, remove the ' |bash' to inspect code
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash

#after installing script on user account, source it to your .bashrc
source ~/.bashrc

#installs most recent lts version of node
#can also use nvm install with direct version like 'nvm install v14.10.0'
nvm install lts/fermium

#install npm after node and nvm are done
sudo apt install npm

#USEFUL COMMANDS:
#show all versions of Node already installed
nvm list

#show all available versions of Node that can be installed
nvm list-remote

#switch Node versions
nvm use v14.10.0

#check current node version in use
node -v
```

* **Windows:**<br>

1. Download Node.js installer at [the Node.js website](https://nodejs.org/en/download/). I would recommend downloading the LTS version.

2. Run the downloaded software and continue through the set-up wizard. Leave all of the options as default, unless you specifically want something changed. Then click 'install'.

3. Open a new PowerShell window as administrator and verify that node was installed successfully by running `node -v` and `npm -v`. These should show the versions of node and npm.

4. To install a newer version of node, repeat the same process, run the install wizard and overwrite over the old node version.<br>

## Running the Application
After installing Node.js and npm successfully, open a console window (if you're on Windows use PowerShell) in the directory of the cloned GitHub repository. Here, we will execute a few commands to get everything set up.
1. First, change to the 'client' directory and run the ```npm install``` command to install all of the necessary dependencies that are listed in the package.json file.

2. Next, change to the 'server' directory and run the same ```npm install``` command to install the back-end dependencies.

3. After installing the dependencies, you will need to have two terminal windows to run the back-end server and the front-end web server. You can run only the front-end server, but the data will not be accurate as the back-end cannot pull the data from the database. To start the servers, have one terminal opened in the 'client' directory and one in the 'server' directory. In both terminals, run the ```npm start``` command. You should then receive a message like the one shown below.

![npm-msg](https://i.gyazo.com/40b2a298a5dba340edb3f1a05e21ac1d.png)

## Troubleshoot
If you get the "_Failed to load config_" error when compiling the client-side then edit the `client/package.json` file and delete the following block of code.<br>
![Error-msg](https://i.gyazo.com/aa5b2d2f5fc97bc125fec56a6849e981.png)<br>
![Code-block](https://i.gyazo.com/18d5985377e2c6fd0d1d405d1c50781d.png)

## Guides for using GitHub CLI
https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu/<br>
https://www.geeksforgeeks.org/how-to-install-configure-and-use-git-on-ubuntu/