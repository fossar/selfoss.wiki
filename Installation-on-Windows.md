#Example step by step installation with WAMP server on Windows 7

This is a detailed guide to get a working selfoss installation using **Apache server** & **MySQL** (WAMP server) with Windows 7 as the host OS. These steps can be used as guidance for installation in other Windows versions.

**NOTE: If you're comfortable doing the windows equivalent of steps 1-4 provided on this page:
http://selfoss.aditu.de/, feel free to skip directly to step 9.**

#### 1. Click the download selfoss button on the selfoss home page: 
(Below the fancy box icon)
``` bash
http://selfoss.aditu.de/
```
####2. Extract the zipped folder using WinZip 
```bash
Right Click on the zipped folder (selfoss v2.1.3)-> Extract here
```

####3. Copy the newly extracted folder 'selfoss' and paste it into the www directory of your WAMP server 

####4. Make the following folders writeable:
```
data/cache,    
data/favicons, 
data/logs, 
data/thumbnails, 
data/sqlite   
public/ writeable
```
**Tip:** If you don't have write permissions **first obtain ownership of the files** 
```
Right click on folder -> Properties -> Security tab -> Edit permissions
```

#### 6. Create a copy of file called defaults (extension is .ini) and rename it to config and make the following changes: (config.ini will override default.ini)
- Change **DB type to mysql**
- If you have username and password replace it with default values in file. Otherwise keep it as root and 'no password'

```
e.g.
[globals]
db_type=mysql
db_host=localhost
db_database=selfoss
db_username=root
db_password=
db_port=3306
```
** Note: Do not delete the [globals] line.**         


####7.In mysql the database selfoss will not be automatically created.

- Go to MySQL console
- Use the command 

```bash
create database selfoss;
```

#### 8. Now you will need to create windows equivalent of cronjob in linux.

Windows equivalent of linux terminologies:

cronjob - **scheduled task**  
crontab- A program which triggers the cronjob. Here we are using a **batch file**

To update the feeds,

Start by **adding the path for php:**
- Click Start
- Right Click Computer – Properties
- Click Advanced system settings
- Click Environment variables
- Go to the end of the path (it ends with a semicolon)
Add the path where php is installed & don't forget to end with a semicolon.

```bash
e.g. C:\wamp\bin\php\php5.5.12;
```


####9. Next create a batch file: (To be used as crontab)

- Open up a new file in notepad


Enter the following line:

**start “URL of your webserver”/update**
```bash
e.g. start localhost/www/selfoss v2.1.3/update
```
####10. Go to Windows Task Scheduler.
- Right click on Computer-> Manage 
- Click on scheduled tasks library
- Click on create a new task button on right pane.
- Give a name for the task
- Go to triggers tab and under Advanced settings, change the settings to every 5 minutes and indefinitely (this will update your feeds every 5 minutes)
- Go to actions tab and click on browse. In that give the path for the batch file that you created earlier.
- Right click on scheduled task-> Run


Your feeds will be updated every 5 minutes.

####Some important notes:
1. Check the apache server **error log** for any errors. On your WAMP server, go to 
```
WAMP server->apache->error log
```
2. If you are getting an error saying error in configuration, try renaming all the htaccess files (Windows won’t accept files with no name)

3. If you are getting **server error 500**, then you have not created a database with name **selfoss**.

4. If you are getting a basic text display **without graphics** then,
copy the files inside public folder (which contain css, font etc) to www directory of wamp.