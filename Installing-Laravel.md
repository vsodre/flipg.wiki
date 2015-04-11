To install and use laravel, follow the commands explained here: http://laravel.com/docs/5.0/installation
After you finished installing laravel, verify if your OS has mcrypt installed, if not run:

sudo apt-get install mcrypt
sudo php5enmod mcrypt

And then restart the server: service apache2 restart ( or apache2ctl restart )