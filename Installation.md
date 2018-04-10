1. Get the OrderPortal source and files using one of the following alternatives:
   1. Download [the latest release](https://github.com/pekrau/OrderPortal/releases) from GitHub.
   2. Clone the original GitHub repo.

      ```$ git clone https://github.com```

   3. Fork the original GitHub repo, and then do clone, as in `ii` above.

2. Place the distribution directory tree where it can be found in your Python path, or adjust your Python path 
   in e.g. your `.bashrc` file.

      ```
      PYTHONPATH="${PYTHONPATH}:${HOME}/OrderPortal"
      export PYTHONPATH
      ```

3. Create a YAML settings file `settings.yaml` from the `settings_template.yaml` file. This file contains all site-specific configurations. Edit it according to your needs.

4. The `site` directory contains files that may be tailored to your site. The files include order status and transitions definitions, icons, and message templates.

   Make your own copy of this directory and set the variable `SITE_DIR` in your `settings.yaml` file to point to that directory. The files in the original `site` directory are liable to changes when pulling new distributions from GitHub.
 
5. Download and install the required third-party Python modules; see the `requirements.txt` file.

6. **Note**: The jQuery, Bootstrap and Datatables files (CSS and Javascript) do not need to be installed locally. The default is to use the recommended Content Delivery Network (CDNs) for these.

7. Create the log and backup directories, and state their file paths in the `settings.yaml` file.

8. Install the CouchDB system.
   1. Create the database within CouchDB to hold the data, e.g. `orderportal_ngi`
   2. Create the user account for interacting with the CouchDB database and set its password.
   3. Set the user account to be both admin and user of the specific CouchDB database. This will disallow the so-called admin party mode for the CouchDB database.
   2. The `DB_SERVER` variable in the `settings.yaml` file is the URL for connecting to the CouchDB database. It must contain the user account and password: `http://user-account:password@localhost:5984/`

9. Initialize the database and create the first admin user:

    ```
    $ cd orderportal/init
    $ python init_database.py
    $ python create_admin.py
    ```

10. Set up autostart of tornado server on system boot. This depends on your operating system.

11. Set up your outward-facing httpd server (e.g. Apache, nginx, or similar) to do proxy forward for the tornado server.

12. Start the tornado server, and restart the outward facing httpd server.

13. Set up the cron jobs. The first cron job below is required. It looks for recently created messages to send as email; the app itself does not send emails. The second cron job creates dumps of the entire database. This latter job is optional but recommended. This is an example crontab file; adjust to your site:

    ```
    PYTHONPATH=/home/ngi/OrderPortal
    * * * * *   python2 /home/ngi/OrderPortal/orderportal/scripts/messenger.py >> /var/log/orderportal_ngi/messenger.log 2>&1
    22 33 * * *   python2 /home/ngi/OrderPortal/orderportal/scripts/dump.py
    ```
