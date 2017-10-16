Read carefully following instructions before you update your selfoss installation. It's important that after upgrading you run `composer install` as previous versions did not use composer so it is required in order to properly _configure_ the system and added modules.

1. Backup your database and your "data" folder
   **IMPORTANT:** don't delete the "data" folder. Delete all old files and folders excluding the folder "data".
1. Upload all new files and folders excluding the data folder (IMPORTANT: also upload the invisible .htaccess files).
1. Enter the directory of your install
1. Type `composer install`
1. Rename your folder `/data/icons` into `/data/favicons`
1. Delete the files `/public/all-v*.css` and `/public/all-v*.js`
1. Clean your browser cache.