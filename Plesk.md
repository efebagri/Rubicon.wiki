> Prerequisites:
[Plesk Webserver](https://www.bindyourserver.com/#pricing)

- **Step 1: First, we create a domain or any subdomain in Plesk.**
<img src="https://user-images.githubusercontent.com/81169584/193910742-29f1d9b1-ddcc-4f94-b6bd-90146b38fc22.png" height="400"><br/>
- **Step 2: After that we already set the hosting setting. Here we extend the root directory only to /public.**
<img src="https://user-images.githubusercontent.com/81169584/193911241-51af50bd-0f44-4439-be3b-29b8a54fca4e.png" height="400"><br/>
<img src="https://user-images.githubusercontent.com/81169584/193911241-51af50bd-0f44-4439-be3b-29b8a54fca4e.png" height="400"><br/>
- **Step 3: Then upload all files to the webspace and create a database. Once the database is created, log in via PhpMyAdmin and import the provided .sql file.**
<img src="https://user-images.githubusercontent.com/81169584/193912027-f96898ad-621c-4fa6-947e-6d141a23b8bc.png" height="400"><br/>
<img src="https://user-images.githubusercontent.com/81169584/193912373-2b0caad6-c1c4-4aa3-9f0c-85cbca8b3513.png" height="400"><br/>
- **Step 4: Now adjust the .env (configuration file). For this the database information and the page URL are needed. With the page URL it is to be noted urgently that after the URL a backslash so-called "/" must be entered.**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193903325-76027f04-1a46-4cbb-b7e7-99a8e7ab9225.png" height="400"><br/>
- **Step 5: Now one last step is necessary. You have to use the PHP Composer. For this you just have to press on the domain at Plesk, then on PHP Composer and print on search. Plesk will now collect all the information. Once Plesk has all the information, you only have to press Update (not Install).**<br/>
<img src="https://user-images.githubusercontent.com/81169584/193913167-417ff0f4-6805-49ba-9b86-d0b0278b5936.png" height="400"><br/>
<img src="https://user-images.githubusercontent.com/81169584/193913424-18818446-a66c-455c-b190-e4a1a2cd5661.png" height="400"><br/>
<br/>
👏 Herewith you have successfully set up your framework on your computer