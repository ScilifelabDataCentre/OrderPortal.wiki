1. The OrderPortal distribution.
   1. Download from GitHub.
   2. Place in a directory which is present in your Python path (or adjust the path).
   3. Create a configuration file (YAML formt) named for the machine, e.g. `tools.yaml`. This file contains all site-specific configurations.
   4. Create a site subdirectory to contain logo image file, data configuration files, etc. The configuration file must be edited to point to the files.
2. Download and install the required third-party Python modules. **Note**: The jQuery, Bootstrap and Datatables files (CSS and Javascript) need no longer be installed locally. The default is to use the recommended Content Delivery Network (CDNs) for these.
3. Install the CouchDB system.
   1. Create the database within CouchDB to hold the data, e.g. `orderportal_ngi`
   2. If required, set account name and password for the CouchDB account to use. The configuration file must contain this information.
4. Initialize the database and create the admin user.

    > `$ cd orderportal/scripts`  
    > `$ python init_database.py`  
    > `$ python create_admin.py`

5. Load accounts from the old portal.

    > `$ cd orderportal/ngi`  
    > `$ python load_accounts.py`

6. Load the orders from the old portal.
   1. Login to portal, create the form, and load the form JSON file.
   2. Load the orders.
   3. Load the current status from Clarity LIMS.

    > `$ cd orderportal/ngi`  
    > `$ python load_orders.py`  
    > `$ python load_clarity_projects.py`

