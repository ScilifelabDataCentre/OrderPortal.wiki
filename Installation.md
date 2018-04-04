1. Get the OrderPortal source and files using one of the following alternatives:
   1. Download [the latest release](https://github.com/pekrau/OrderPortal/releases) from GitHub.
   2. Clone the original GitHub repo.

      ```$ git clone https://github.com/pekrau/OrderPortal.git```

   3. Fork the original GitHub repo, and then do clone, as in ii above.

2. Place the distribution directory tree where it can be found in your Python path, or adjust your Python path 
   in e.g. your `.bashrc` file.

      ```
      PYTHONPATH="${PYTHONPATH}:${HOME}/OrderPortal"
      export PYTHONPATH
      ```

3. The site` directory contains the files that you may want to create modified versions of for your site. This includes icons for your web site.

    Do not change the original files! Make copies of them giving site-specific names. In this way, when you pull new distributions from GitHub, your changes will not be overwritten.

4. Create a YAML settings file using the `settings.yaml` file as template. This file contains all site-specific configurations. The web app will try to find a settings file called, in order:
    1. `{hostname}.yaml`
    2. `default.yaml`
    3. `settings.yaml`

    The value of `{hostname}` can be found by

    ```
    $ python -c "import socket; print socket.gethostname().split('.')[0]"
    ```

5. Download and install the required third-party Python modules:

    ```
    $ pip install tornado
    $ pip install couchdb
    $ pip install pyyaml
    $ pip install markdown
    ```

6. **Note**: The jQuery, Bootstrap and Datatables files (CSS and Javascript) do not need to be installed locally. The default is to use the recommended Content Delivery Network (CDNs) for these.

7. Create the log and backup directories, and state their file paths in the settings file.

8. Install the CouchDB system.
   1. Create the database within CouchDB to hold the data, e.g. `orderportal_ngi`
   2. If required, set account name and password for the CouchDB account to use. The OrderPortal settings file must contain this information.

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
