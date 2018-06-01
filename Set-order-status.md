The API can be used to set the status of an order. The allowed status transitions are the same as in the web interface, and depend on the current status of the order and the role of the account.

The allowed transitions and their URLs are provided in the JSON data for the order in the form of a dictionary with the target states as key and as value another dictionary with the key ``href`` and the corresponding URL as value. One must use the HTTP method POST for these URLs, since they change the order.

See the example script [api_submit_order.py](../blob/master/orderportal/scripts/api_submit_order.py) for the code used to submit an order. Similar code is used for other status transitions.

