There is an application programming interface (API) using JSON.

The web pages having a link ![](../raw/master/orderportal/static/json.png) `JSON` which leads to the JSON format representation of the entity in the page.

The account to be used for API interactions must have its API key set. That key provides authentication for programmatic access to the API. Set it by checking the box `Set new API key` in the **edit page** of your account. The user identified by the API key has the same privileges in the API as in the web interface.

The JSON for the entities may contain links to other entities or actions. The design is inspired by (but not identical to) the proposed standard Hypertext Application Language (HAL). See Mike Kelly's original proposal at http://stateless.co/hal_specification.html and the (defunct) IETF proposal at https://tools.ietf.org/html/draft-kelly-json-hal-08. The most important difference is that the key `links`, rather than `_links`, is used.

There are a number of sample scripts showing various interactions with the API. Please note that the example script uses the third-party module `requests` (see [here](http://docs.python-requests.org/en/master/)) which is much nicer to work with than the standard `urllib` module.

- [Get order data](Get-order-data)
- [Create an order](Create-an-order)
- [Edit an order](Edit-an-order)
- [Set the order status](Set-order-status)
- [Upload an order report](Upload-an-order-report)