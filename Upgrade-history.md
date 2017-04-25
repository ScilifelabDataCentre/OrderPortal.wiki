To upgrade the system, follow [these instructions](Upgrading-the-system).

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

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.7.1).
- Cleaned up some help texts, moved Markdown link to top of edit page.
- Made URLs in JSON absolute.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.7.0 (2016-09-28)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.7.0).
- Added field value processor framework.
  - Can be used to further check validity of input values, according to site-specific rules.
  - Intended to be used for extracting information from uploaded files, but this has not been attempted yet.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.6.2 (2016-09-19)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.6.2).
- Added multiselect field.
- Bug fix for conditional field.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.6.1 (2016-09-15)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.6.1).
- Bug fix for moving fields with mixed-case identifiers.
- Bug fix for select radio button conditionals.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.6.0 (2016-09-14)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.6.0).
- Files attached to an order are copied when order is cloned.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.5.7 (2016-09-13)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.5.7).
- Allow file input fields in forms.
- Better error message when CouchDB is down.
- A number of minor cleanups.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.5.6 (2016-09-05)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.5.6).
- A number of minor fixes. The main improvement for admins is a new method for moving fields in a form. Files (documents) handling has also been improved to better allow uploading and using images.
- Does not require loading CouchDB design documents.
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.4 (2016-06-07)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.4).
- A few security improvements. Many recent failed login attempts disables an account. A couple of cross-site scripting holes have been closed.
- Requires loading CouchDB design documents, using `scripts/load_designs.py`
- No breaking changes to CouchDB data contents or format since previous versions.

### Version 2.3 (2016-05-26)

- The release is [here](https://github.com/pekrau/OrderPortal/releases/tag/v2.3).
- Added JSON output and access for scripts based on an API key set for each account.
- Requires loading CouchDB design documents, using `scripts/load_designs.py`
- No breaking changes to CouchDB data contents or format since previous versions.
