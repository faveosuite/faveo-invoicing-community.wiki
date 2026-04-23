This document provides detailed instructions on manually updating the Faveo Invoicing from GitHub.

> Note: It is crucial to back up both the database and file system before proceeding with the manual update.		

## Backup File System & Database
To ensure data safety, follow these steps to back up the file system and database via the command line:

- **Database Backup using `mysqldump`**  
  Assume your database name is `faveo`.
```
mysqldump faveo > faveo-db-bkp.sql
```

- **Database Backup with Root Password Protection**
If your database is protected with a root password:
```
mysqldump -u root -p faveo > faveo-db-bkp.sql
```

- **File System Backup**
Assuming the root directory of Faveo Invoicing is located at /var/www/faveo:
```
zip -r faveo-fs-bkp.zip /var/www/faveo
```

> 
> ❌ PS: Do not proceed with the update without completing the backup.


## Manual Update of Faveo Invoicing
Follow these steps to manually update the Faveo Invoicing:

1. **Download the Latest Version**
Visit the Faveo Invoicing <a href="https://github.com/faveosuite/faveo-invoicing-community/tree/master" target="_blank" rel="noopener">Official Github Master Branch</a> and download the latest master branch as a ZIP file.

2. **Upload the ZIP File**
Transfer the downloaded ZIP file `(faveo-invoicing-community-master.zip)` to the server where the Faveo Invoicing is hosted.


3. **Extract and Replace Files**
Extract the contents of the ZIP file and replace the existing code in the Faveo root directory. Assume the Faveo root directory is `/var/www/faveo`:

```
unzip faveo-invoicing-community-master.zip -d /var/www/faveo
```

> -  When prompted to overwrite existing files, press A (for All) and hit Enter.
> -  If your Faveo Invoicing root directory is different, adjust the destination path accordingly.


4. **Update File Ownership**
Ensure the correct file ownership by executing the following command based on your server's OS:

**RHEL Based Servers**
```
chown -R apache:apache /var/www/faveo
```

**Debian Based Servers**
```
chown -R www-data:www-data /var/www/faveo
```

5. **Finalize the Update**
Navigate to the Faveo root directory and synchronize the database by executing:
```
php artisan database:sync
```

> ✅ Refresh the Faveo Invoicing page in your browser. You should now see the latest version.
