# Devsetup  
  
1. Install Git, Composer and NodeJs(Only if you want to change css or js)  
2. Clone the Repo to your machine
3. Navigate with your terminal to the root folder of the project and type `composer install`, composer will then install all needed libs and will generate some files that you need  
4. Then go the config folder and copy the main.ini.example and rename it to main.ini, if this is done config your database connection  
5. Import the export.sql in your local database
6. Now you can run the application, if you dont want to do any frontend stuff your done 
7. So for the forntend stuff you have to open the terminal againg and type `npm install`  
8. After npm install all you can simply run this command `gulp`  
9. Your done, have fun!