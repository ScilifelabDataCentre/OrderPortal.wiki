Be sure to make a backup of the entire system before doing an upgrade. This is best done using the `scripts/dump.py` script which writes out all entities and logs in the database to a tar file.
See the documentation at the top of that script for more information.

Do the following to upgrade the OrderPortal system:

1. Download [the latest release](https://github.com/pekrau/OrderPortal/releases) from GitHub.
2. Load any new CouchDB design documents that may have been defined using `scripts/load_designs.py`. This script just alters the index definitions in CouchDB. It does not change the database contents. It is therefore harmless to run.
3. Restart the tornado app. This is required unless you are running in debug mode, in which case the tornado server notices that the source code has changed, and restarts itself.

There is a page describing the [upgrade history](Upgrade-history) of the system.