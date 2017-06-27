# Welcome to the concertoinstall wiki!
## # concerto is a digital signage system
there are different method through which you can install concerto some of them are:
* debian package
* virtual machine
* source installation
## setup requirement
in this test i have used a linux ubuntu 16.04 lts
concerto2 requires a webserver capable of running ruby on rails application 
* a webserver (i have used a apache2 webserver since its simple as possible to configure it)
* A Rack-compatible adapter( Phusion passanger- Apache)
* A Database(i have used mysql)
# 1. installation through debain package
this is one of the quickest setup i have gone through
the full concerto package(concerto-full) will include imagemagick, ruby, Mysql client librie, Apache2 and other required libraries . package are droped in /usr/share/concerto and perform a few post-installation tasks:
## for the beginner's installation of prerequisites
### 1. installation of A webserver( apache2)
Apache2 webserver is easily install using a ubuntu package manager(apt). you can follow the instruction below
1. `sudo apt-get update` (update the newest version of package dependencies)
2.  `sudo apt-get install apache2 `(sudo is used for root privilege)
when apache2 is installed you can restart the apache2  with 
`sudo systemctl restart apache2`(command)
you can adjust firewall to allow traffic
`sudo ufw app list` (check the application profile)
`sudo ufw app info "Apache Full" `
Output
Profile: Apache Full
Title: Web Server (HTTP,HTTPS)
Description: Apache v2 is the next generation of the omnipresent Apache web
server.

Ports:
  80,443/tcp
Allow incoming traffic for this profile:

`sudo ufw allow in "Apache Full"`

You can do a spot check right away to verify that everything went as planned by visiting your server's public IP address in your web browser 
http://your_server_IP_address or localhost
### 2.install mysql
`sudo apt-get install mysql-server`  (install the mysql server)
During the installation, your server will ask you to select and confirm a password for the MySQL "root" user. This is an administrative account in MySQL that has increased privileges. 
### 3. install ruby
the first step is to install some dependencies for Ruby.
`sudo apt-get update`
`sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev nodejs`
there are different method through which you can install Ruby. most people use `rbenv` i am choosing `rbenv` as method:

`git clone https://github.com/rbenv/rbenv.git ~/.rbenv `

`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc`

**echo 'eval "$(rbenv init -)"' >> ~/.bashrc**

`exec $SHELL`

`git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build`

`echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc`

`exec $SHELL`

`rbenv install 2.4.0`

`rbenv global 2.4.0`

`ruby -v`
The last step is to install Bundler

`gem install bundler`

rbenv users need to run 

`rbenv rehash`  after installing bundler.

### 4. install Phusion passanger+ apache2 module
install pgp key and HTTPS support for apt

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7`

`sudo apt-get install -y apt-transport-https ca-certificates`

### add phusion repository

`sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger xenial main > /etc/apt/sources.list.d/passenger.list'`

`sudo apt-get update`

`install passanger+ apache2 module`

`sudo apt-get install -y libapache2-mod-passenger`

### enable tha passanger Apache module and restart apache

`sudo a2enmod passenger`

`sudo apache2ctl restart`

check installation

`sudo /usr/bin/passenger-config validate-install`

all check should pass. if anything doesn't pass please follow the suggestions on screen.

check whether has started on passenger core process

`sudo /usr/sbin/passenger-memory-stats`

you should see passenger and apache processs running
## installation of concerto as Debian package
install curl if you haven't

`sudo apt-get install curl`
Add Concerto repository using:
`curl get.concerto-signage.org/add_repo.sh | sh`

Install Concerto via APT: 

`sudo apt-get install concerto-full`

during the installation you will be prompted to a dialogue box for setting concerto mysql password.
either you can set it up or exit for later setup in  A sample MySQL database configuration file  provided in config/database.yml.mysql 

Configure Concerto Vhost in 

`/etc/apache2/sites-available/concerto` as needed

Active Concerto VHost: 

`sudo a2ensite concerto && sudo apache2ctl restart` 

making sure that any conflicting vhosts such as the default are disabled: 

`sudo a2dissite 000-default`

now on the webpage type 

`http://your_server_IP_address or localhost` to start concerto