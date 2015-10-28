This page is a work in progress.

# Dependencies

ipfs.pics has only been tested on a lamp stack. 

You'll need apache, php and MySQL:

`sudo apt-get install apache2`

`sudo apt-get install php5 libapache2-mod-php5`

`sudo apt-get install mysql-server php5-mysql`

[This](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04) is a detailed tutorial for this step.

You will need nodejs for now (soon to be deprecated): 

`sudo apt-get install nodejs`

You'll also need to [install](http://ipfs.io/docs/install/) and [configure](http://ipfs.io/docs/getting-started/) ipfs.

# Setting up

Go to your web directory: 

`cd /var/www/`

You can then clone the repo

`git clone git@github.com:ipfspics/server.git`

If you only have ipfs.pics on your server, you can remove the default folder and rename the one you just cloned:

`rm html/ -R`

`mv server html`

You have to [activate mod_rewrite in apache](https://www.digitalocean.com/community/tutorials/how-to-set-up-mod_rewrite):

`sudo a2enmod rewrite` and restart your apache server: `service apache2 restart`

You have to edit your apache config to allow rewrites in this directory:

`sudo vim /etc/apache2/sites-available/000-default.conf`

If you have multiple projects on your server, you can use [multiple virtual hosts](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts).

//todo: configuring rewrite rules

# Configuring the database

# Running it

//todo: talking about the supervise tool

