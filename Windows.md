# ♾️ XAMPP Installation
> Prerequisites:
[XAMPP](https://www.apachefriends.org/de/index.html)<br/>

- **Step 1: Upload the files to the root directory and import the provided .sql file into PhpMyAdmin.**
- **Step 2: Now customize the .env (configuration file). The database information and the page URL are required for this. For the page URL, it is important to note that a backslash "/" must be entered after the URL.**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193903325-76027f04-1a46-4cbb-b7e7-99a8e7ab9225.png" height="400"><br/>
- **Step 3: Go to your directory where the framework is located.**<br/>
Next, execute this command:<br/>
⚠️ The path may be different for you.<br/><br/>

```powershell 
C:\xampp\php\php.exe composer.phar install
```
<br/><br/>
<img src="https://media.discordapp.net/attachments/899676897120763914/940777404601860126/unknown.png">
<br/>

# ♾️ Laragon Installation
> Prerequisites:
[Laragon](https://laragon.org/download/)

- **Step 1: Drag the framework to the root directory.**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193898720-2a27de83-662f-4eeb-a4b2-6c2da777cebf.png" height="400"><br/>
- **Step 2: Here we extend the document root directory to /public only.**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193900399-2d56323b-df78-448f-a3af-cfad1ea88661.png" height="400"><br/>
- **Step 3: Then upload all files to the webspace and create a database. Once the database is created, log in via PhpMyAdmin and import the provided .sql file.**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193910276-ec97d544-a6b2-4926-8c63-ad8eea751dc2.png" height="400"><br/>
- **Step 4: Now customize the .env (configuration file). The database information and the page URL are required for this. For the page URL, it is important to note that a backslash "/" must be entered after the URL.**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193903325-76027f04-1a46-4cbb-b7e7-99a8e7ab9225.png" height="400"><br/>
- **Step 5: Now one last step is necessary. You have to use the PHP Composer. For this you have to download the composer.phar and put it in your root directory.**<br/>
[[🢛 Download]](https://getcomposer.org/download/2.4.2/composer.phar)<br/>
<img src="https://user-images.githubusercontent.com/81169584/193904850-c608a90f-7328-4c7e-b62a-d26bab2518e5.png" height="400"><br/>
<br/>
Next, execute this command:<br/>
⚠️ The path may be different for you.<br/><br/>
<img src="https://user-images.githubusercontent.com/81169584/193905772-7b6db572-90c9-40f8-85e7-d92dafb6461d.png" height="400"><br/>

```powershell 
D:\laragon\bin\php\php-8.1.10-Win32-vs16-x64\php.exe composer.phar install
```

<br/>
👏 Herewith you have successfully set up your framework on your computer