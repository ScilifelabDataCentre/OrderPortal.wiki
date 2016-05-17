1. The OrderPortal distribution.
   1. Download from GitHub.
   2. Place in a directory which is present in your Python path (or adjust the path).
   3. Create a configuration file (YAML formt) named for the machine, e.g. `tools.yaml`. This file contains all site-specific configurations.
   4. Create a site subdirectory to contain logo image file, data configuration files, etc. The configuration file must be edited to point to the files.
2. Download and install the required third-party Python modules. **Note**: The jQuery, Bootstrap and Datatables files (CSS and Javascript) need no longer be installed locally. The default is to use the recommended Content Delivery Network (CDNs) for these.
3. Install the CouchDB system.
   1. Create the database within CouchDB to hold the data, e.g. `orderportal_ngi`
   2. If required, set account name and password for the CouchDB account to use. The configuration file must contain this information.
4. Initialize the database and create the first admin user.

    > `$ cd orderportal/scripts`  
    > `$ python init_database.py`  
    > `$ python create_admin.py`

5. Set up autostart of tornado server on system boot. Two sample scripts are provided: [etcinitd_orderportal.conf](../blob/master/orderportal/ngi/etcinitd_orderportal.conf) for SysV /etc/init.d, and [upstart_orderportal.conf](../blob/master/orderportal/ngi/upstart_orderportal.conf) for Ubuntu upstart. Choose the relevant one and adjust to fit your system.

6. Your outward-facing httpd system must be set up to do proxy forward to the tornado server. Follow the instructions for yous system.
