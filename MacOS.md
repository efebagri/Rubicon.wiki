# ♾️ XAMPP Installation
> Prerequisites:
[XAMPP](https://www.apachefriends.org/de/index.html)<br/>

- **Step 1: Upload the files to the root directory and import the provided .sql file into PhpMyAdmin.**
- **Step 2: Now customize the .env (configuration file). The database information and the page URL are required for this. For the page URL, it is important to note that a backslash "/" must be entered after the URL.**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193903325-76027f04-1a46-4cbb-b7e7-99a8e7ab9225.png" height="400"><br/><br/>
- **Step 3: Install Composer on MacOS! First click Open Terminal and then run the following commands:<br/>**<img src="https://i.imgur.com/3KRJX6V.png">

```shell
cd /opt/lampp/htdocs/
sudo apt-get update -y
sudo apt-get install curl -y
sudo curl -s https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer install
```
- **Step 4: Enable .htaccess & set root directory<br/>**

```shell
nano /opt/lampp/apache2/conf/httpd.conf
```
Add to the first line:
```shell
DocumentRoot "/opt/lampp/htdocs/public".
Alias /bitnami/ "/opt/lampp/apache2/htdocs/public/"
Alias /bitnami "/opt/lampp/apache2/htdocs/public"
```
To enable .htaccess add this
```shell
LoadModule rewrite_module modules/mod_rewrite.so
```
<hr/>

**Example:**
```text
DocumentRoot "/opt/lampp/htdocs/public".
Alias /bitnami/ "/opt/lampp/apache2/htdocs/public/"
Alias /bitnami "/opt/lampp/apache2/htdocs/public"

<Directory "/opt/lampp/apache2/htdocs">
    Options Indexes FollowSymLinks
    AllowOverride All
    LoadModule rewrite_module modules/mod_rewrite.so
    Order allow,deny
    Allow from all
</Directory>
```
![](https://i.imgur.com/Li6Mq20.png)

<hr/>

- **Step 5: PhpMyAdmin Access Forbidden Error 403 Fix<br/>**
```shell
nano /opt/lampp/etc/extra/httpd-xampp.conf
```
Within this file, find the block ``<Directory "/opt/lampp/phpmyadmin">``<br/>
Update this block and replace ``Require local`` with ``Require all granted``<br/>
Save the file and restart the Apache service using the stack manager.<br/>

![](https://i.imgur.com/xpcKxUy.png)

- **Step 6: Change PhpMyAdmin root Password<br/>**
```shell
nano /opt/lampp/phpmyadmin/config.inc.php
```
Change ``$cfg['Servers'][$i]['AllowNoPassword'] = true;`` to ``$cfg['Servers'][$i]['AllowNoPassword'] = false;``<br/>
And ``$cfg['Servers'][$i]['password'] = '';`` to ``$cfg['Servers'][$i]['password'] = 'MY_SAVE_PASSWORD';``

![](https://i.imgur.com/N7xzVEJ.png)
