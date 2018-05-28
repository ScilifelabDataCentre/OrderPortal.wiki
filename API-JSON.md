It is possible to read account and order data using an application programming interface (API) that works with JSON. Access privileges are the same as for the web interface.

The pages having a link ![](../raw/master/orderportal/static/json.png) `JSON` can be downloaded in JSON format.

The account to be used for API interactions must have its API key set. That key provides authentication for programmatic access to the API. Set it by checking the box in the **edit page** of your account.

A sample script for downloading an order is available [try_api.py](../blob/master/orderportal/scripts/try_api.py). Please note that the example script uses the third-party module `requests` (see [here](http://docs.python-requests.org/en/master/)) which is much nicer to work with than the standard `urllib` module.

- [Setting the order status](Setting-order-status)
- [Uploading an order report](Uploading-an-order-report)