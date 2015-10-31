# Dependencies

ipfs.pics has only been tested on a lamp stack, on Ubuntu 14.04. 

You'll need apache, php and MySQL:

`sudo apt-get install apache2`

`sudo apt-get install php5 libapache2-mod-php5 php5-curl`

`sudo apt-get install mysql-server php5-mysql`

[This](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04) is a detailed tutorial for this step.

You will need nodejs for now (soon to be deprecated): 

`sudo apt-get install nodejs`

You'll also need to [install](http://ipfs.io/docs/install/) and [configure](http://ipfs.io/docs/getting-started/) ipfs. A reboot after those steps is recommended. 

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

In the db folder, there should be 5 SQL files named ipfspics-DB_1 through 5. Run the following command :

`cat ipfspics-DB_*.sql | mysql -u root -p`

Then enter your database's root password, it will create the database and tables needed for your ipfs.pics server.

# Running it

Make sure the ipfs daemon and the ipfs wrapper are running:

`ipfs daemon`

`nodejs server.js`

For running ipfs in production, we recommand using the [supervise](http://cr.yp.to/daemontools/supervise.html) tool from the package `daemontools`.

# Creating upload folder

For uploads to work, you must create a folder named "upload" in the root of project, to which the webserver has read and write permissions:

`mkdir upload`
`chown -R :_www upload && chmod -R g+rw upload`