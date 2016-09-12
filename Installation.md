1. The OrderPortal distribution.
   1. Download [the latest release](https://github.com/pekrau/OrderPortal/releases) from GitHub.
   2. Place in a directory which is present in your Python path (or adjust the path).
   3. Create a **settings file** (YAML format) using the `example_settings.yaml` file as template. This file contains all site-specific configurations. If the server machine is called `xyz`, call the file `xyz.yaml` for simplicity, since the app will look for it by default. Otherwise you will have to specify the file name as a command-line option.
   4. Create a site subdirectory to contain logo image file, data settings files, etc. The settings file must be edited to specify this site subdirectory.
2. Download and install the required third-party Python modules.
3. **Note**: The jQuery, Bootstrap and Datatables files (CSS and Javascript) need no longer be installed locally. The default is to use the recommended Content Delivery Network (CDNs) for these.
4. Install the CouchDB system.
   1. Create the database within CouchDB to hold the data, e.g. `orderportal_ngi`
   2. If required, set account name and password for the CouchDB account to use. The OrderPortal settings file must contain this information.
5. Initialize the database and create the first admin user:

    > `$ cd orderportal/scripts`  
    > `$ python init_database.py`  
    > `$ python create_admin.py`

6. Set up autostart of tornado server on system boot. Two sample scripts are provided: [etcinitd_orderportal.conf](../blob/master/orderportal/ngi/etcinitd_orderportal.conf) for SysV /etc/init.d, and [upstart_orderportal.conf](../blob/master/orderportal/ngi/upstart_orderportal.conf) for Ubuntu upstart. Choose the relevant one and adjust to fit your system.

7. Your outward-facing httpd system must be set up to do proxy forward to the tornado server. Follow the instructions for your system.

If you already have an instance of OrderPortal running, you may want to check the [upgrade history](Upgrade-history) and [upgrade using these instructions](Upgrading-the-system).