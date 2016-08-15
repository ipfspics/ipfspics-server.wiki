# Dependencies

ipfs.pics has only been tested on a lamp stack, on Ubuntu 14.04. 

You'll need apache, php and MySQL:

`sudo apt-get install apache2`

We recommend php 7, which is not available by default in the Ubuntu 14.04 repo. [Here](https://www.digitalocean.com/community/tutorials/how-to-upgrade-to-php-7-on-ubuntu-14-04) is a tutorial to obtain it, but everything should work in php 5.6

`sudo apt-get install php7.0 libapache2-mod-php7.0 php7.0-curl`

`sudo apt-get install mysql-server php7.0-mysql`

[This](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04) is a detailed tutorial for this step.

You'll also need to [install](http://ipfs.io/docs/install/) and [configure](http://ipfs.io/docs/getting-started/) ipfs. A reboot after those steps is recommended. 

# Setting up

If not installed, you can acquire git with:

`sudo apt-get install git`

Go to your web directory: 

`cd /var/www/`

You can then clone the repo

`git clone https://github.com/ipfspics/ipfspics-server.git`

If you only have ipfs.pics on your server, you can remove the default folder and rename the one you just cloned:

`rm html/ -R`

`mv server html`

You have to [activate mod_rewrite in apache](https://www.digitalocean.com/community/tutorials/how-to-set-up-mod_rewrite):

`sudo a2enmod rewrite` and restart your apache server: `service apache2 restart`

You have to edit your apache config to allow rewrites in this directory:

`sudo vim /etc/apache2/sites-available/000-default.conf`

After your modifications, it should look like this:

    <VirtualHost *:80>

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/app

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

         <Directory /var/www/html/app>
                        Options Indexes FollowSymLinks MultiViews
                        AllowOverride All
                        Order allow,deny
                        allow from all
         </Directory>
    </VirtualHost>


If you have multiple projects on your server, you can use [multiple virtual hosts](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts).


# Configuring the database

In the db folder, run the following command :

`cat ipfspics-DB.sql | mysql -u root -p`

Then enter your database's root password, it will create the database and tables needed for your ipfs.pics server.

# Running it

Make sure the ipfs daemon and the ipfs wrapper are running:

`ipfs daemon`

For running ipfs in production, we recommand using the [supervise](http://cr.yp.to/daemontools/supervise.html) tool from the package `daemontools`.
