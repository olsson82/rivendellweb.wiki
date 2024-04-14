This is a walkthru on how you install it on your rivendell machine. Please note that this guide is for Debian based distros. Installation on server for other distros may not be the same. 

## Install dependies

### Apache
Sins apache is installed during installation you don’t need to do it. 

If not install it with `sudo apt install apache2`.

### mod_rewrite

You need mod_rewrite setup in apache for this to work. To do so first activate it:

`sudo a2enmod rewrite`

And then you need to modify apache config to allow use of .htaccess files:

Open up the config file:
`sudo nano /etc/apache2/apache2.conf`

And find to set AllowOverride All :
`<Directory /var/www>        
Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
</Directory>`

And then do a restart:

`sudo systemctl apache2 restart`

### PHP
We need php and regular php modules:

`sudo apt install php php-{common,mysql,xml,xmlrpc,curl,gd,imagick,cli,dev,imap,mbstring,opcache,soap,zip,intl}  -y`

### FFMPEG
For the moment we need ffmpeg to check the length of audio files. So install it also.

`sudo apt install ffmpeg`

## Install system
Now we are going to install the system.

Start by login to root user: `su -l`

Go to apache folder: `cd /var/www/html` and remove the index file: `rm index.html`

### Recommended way
Download and unpack the file from latest release inside html folder.

### Not recommended way
Clone the repository inside html folder. **Not recommended as it is under development and can have lot of changes.**

### Data folder
Chmod the data folder so it get read and write access.

## Run the installer
<img src="https://github.com/olsson82/rivendellweb/assets/122672087/b6ec3a83-d54c-4639-acec-f1c4178a2bee" height="400" width="400" >

Open the browser and go to your rivendell machine, and the installation will start.
**No files need to be modified on the system**

### Admin user
During the installation you need to enter a username for system admin rights. This is a regular user that gets admin rights for **Rivendell Web Broadcast** also maby in future possible to change other functions in rivendell that are admin functions.

You can add more admins after installation is done.

### SMTP Settings
The SMTP settings are used to be able to send out email. Right now it is only used for password reset.

### Settings file

System settings are stored in a json file in data directory, where also log edit make json file during edit of logs, and password reset are store info. This solution is so we don’t modify rivendell database with anything more.

## Reverse Proxy
Recommended to use a reverse proxy for your machine, you also need to have https support. This system is tested and will work with cloudflare and also support there upload limit of 100 mb for free user. All uploads uses chunk to split larger files to speed up uploads.

## Updates
In admin dashboard you will get information when there is an update, update will only inform about new updates from release. Download the latest release and update files in your html directory. Clear your cache to remove old js files incase them has been updated.

If needed an update guide will show for you.