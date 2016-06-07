To upgrade the system, follow [these instructions](Upgrading-the-system).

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
