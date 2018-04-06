To upgrade the system, follow [these instructions](Upgrading-the-system). The releases can be found [here](https://github.com/pekrau/OrderPortal/releases).

### Version 3.3.18 (2018-04-06)

- Simplified settings file path default: Now always `settings.yaml`. **NOTE**: May require change in your installation.

### Version 3.3.16 (2018-03-28)

- Cleanup of initialization scripts.
- Various minor fixes.

### Version 3.3.6 (2017-06-14)

- Fixed bug with error message when attempting to set new password.
- No changes of database structure.

### Version 3.3.5 (2017-06-09)

- Account messages now in database, rather than config file.
- The database must be updated by running `scripts/load_account_messages.py`

### Version 3.3.4 (2017-06-08)

- Order messages now in database, rather than config file.
- The database must be updated by running `scripts/load_order_messages.py`

### Version 3.3.3 (2017-06-02)

- Fixed proper error response for API login attempt
- No changes of database structure.

### Version 3.2.1 (2017-05-05)

- Fixed zipfile issue under Python 2.6
- No changes of database structure.

### Version 3.2.0 (2017-05-02)

- Better display of news and events. Separate pages for listing of all such.
- No changes of database structure.

### Version 3.1.2 (2017-04-27)

- Implemented CSV and ZIP outputs for order and orders list.
- Modified JSON for order and order list. Some of these changes are not backwards compatible, so may require modifications in calling scripts.
- No changes of database structure.

### Version 3.0.2 (2017-04-25)

- Account invoice input is now configurable for a site.
- Better usage of DataTables output.
- Numerous minor cleanups in source code.
- No changes of database structure.

### Version 3.0.0 (2017-04-04)

- Numerous bug fixes since last; should not affect the setup and function.
- The site directory containing the site-specific files has been renamed and slightly reorganized. You may have to review your settings file.

### Version 2.8.4 (2016-10-28)

- Search yielding one item redirects to it. Remove non-unique items from search results.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.8.3 (2016-10-25)

- Fixed bug in messenger.py.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.8.2 (2016-10-25)

- Skipped v2.8.1
- Tried to fix visible-if issue. Only half-way there, it seems...
- NGI Clarity LIMS loading script fixed.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.8.0 (2016-10-13)

- The new table field is for tabular input of many records of values. Currently only manual input.
- A processor is a a piece of code that is executed for a field value when the order is saved. It is a Python class which must be installed in a plug-in fashion by the administrator (server access is required). Once installed, it may be used for any field in any form. If it detects any problem, it should raise a ValueError whose message will be shown by the order field value.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.7.1 (2016-10-10)

- Cleaned up some help texts, moved Markdown link to top of edit page.
- Made URLs in JSON absolute.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.7.0 (2016-09-28)

- Added field value processor framework.
  - Can be used to further check validity of input values, according to site-specific rules.
  - Intended to be used for extracting information from uploaded files, but this has not been attempted yet.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.6.2 (2016-09-19)

- Added multiselect field.
- Bug fix for conditional field.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.6.1 (2016-09-15)

- Bug fix for moving fields with mixed-case identifiers.
- Bug fix for select radio button conditionals.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.6.0 (2016-09-14)

- Files attached to an order are copied when order is cloned.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.5.7 (2016-09-13)

- Allow file input fields in forms.
- Better error message when CouchDB is down.
- A number of minor cleanups.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.5.6 (2016-09-05)

- A number of minor fixes. The main improvement for admins is a new method for moving fields in a form. Files (documents) handling has also been improved to better allow uploading and using images.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.4 (2016-06-07)

- A few security improvements. Many recent failed login attempts disables an account. A couple of cross-site scripting holes have been closed.
- Requires loading CouchDB design documents, using `scripts/load_designs.py`
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.3 (2016-05-26)

- Added JSON output and access for scripts based on an API key set for each account.
- Requires loading CouchDB design documents, using `scripts/load_designs.py`
- No breaking changes to CouchDB data contents or format since previous versions.
