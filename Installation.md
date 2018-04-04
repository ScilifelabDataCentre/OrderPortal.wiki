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

3. Make a copy `my-site` of the `site` directory and its contents.

    ```
    $ cd ~/OrderPortal/orderportal
    $ cp -r site my-site
    ```

    Modify the contents according to your needs. For example, create your own logo images and status definitions, or add more status icons.

4. Create a YAML settings file using the `settings.yaml` file as template. This file contains all site-specific configurations. The app will by default try to use a settings file called If the server machine's name is `xyz`, you may call the file `xyz.yaml`, since the app will look for such a file by default.

    Modify the settings file according to your needs. In particular, ensure that the other YAML files specified in the settings file exist and have been modified according to your needs.

2. Download and install the required third-party Python modules:

    ```
    $ pip install tornado
    $ pip install couchdb
    $ pip install pyyaml
    $ pip install markdown
    ```

3. **Note**: The jQuery, Bootstrap and Datatables files (CSS and Javascript) need no longer be installed locally. The default is to use the recommended Content Delivery Network (CDNs) for these.

4. Create the log and backup directories, and define their file paths in the settings file.

5. Install the CouchDB system.
   1. Create the database within CouchDB to hold the data, e.g. `orderportal_ngi`
   2. If required, set account name and password for the CouchDB account to use. The OrderPortal settings file must contain this information.

6. Initialize the database and create the first admin user:

    ```
    $ cd orderportal/init
    $ python init_database.py
    $ python create_admin.py
    ```

7. Set up autostart of tornado server on system boot. Two sample scripts are provided: [etcinitd_orderportal.conf](../blob/master/orderportal/site/etcinitd_orderportal.conf) for SysV /etc/init.d, and [upstart_orderportal.conf](../blob/master/orderportal/site/upstart_orderportal.conf) for Ubuntu upstart. Choose the relevant one and adjust to fit your system.

8. Your outward-facing httpd server (e.g. Apache, nginx, or similar) must be set up to do proxy forward to the tornado server. Follow the instructions for your system.

9. Start the tornado server, and restart the outward facing httpd server.

10. Set up the cron jobs. The first cron job is required. It looks for recently created messages to send as email; the app itself does not send emails. The second cron job creates dumps of the entire database. This latter job is optional but recommended. Here is an example crontab file, adjust to your site:
    > `PYTHONPATH=/home/ngi/OrderPortal`  
    > `* * * * *   python2 /home/ngi/OrderPortal/orderportal/scripts/messenger.py >> /var/log/orderportal_ngi/messenger.log 2>&1`  
    > `22 33 * * *   python2 /home/ngi/OrderPortal/orderportal/scripts/dump.py`  

If you already have an instance of OrderPortal running, you may want to check the [upgrade history](Upgrade-history) and [upgrade using these instructions](Upgrading-the-system).