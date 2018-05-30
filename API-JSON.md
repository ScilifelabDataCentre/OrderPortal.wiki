There is an application programming interface (API) using JSON.

The web pages having a link ![](../raw/master/orderportal/static/json.png) `JSON` can be downloaded in JSON format.

The account to be used for API interactions must have its API key set. That key provides authentication for programmatic access to the API. Set it by checking the box in the **edit page** of your account. The user identified by the API key has the same privileges in the API as in the web interface.

There are a number of sample scripts showing various interactions with the API. Please note that the example script uses the third-party module `requests` (see [here](http://docs.python-requests.org/en/master/)) which is much nicer to work with than the standard `urllib` module.

- [Get order data](Get-order-data)
- [Create an order](Create-an-order)
- [Edit an order](Edit-an-order)
- [Set the order status](Set-order-status)
- [Upload an order report](Upload-an-order-report)