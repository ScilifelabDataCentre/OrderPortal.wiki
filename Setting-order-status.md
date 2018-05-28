[API JSON](API-JSON)

The API can be used to set the status of an order. The allowed status transitions are the same as in the web interface, and depend on the role of the account. The allowed transitions and their URLs are provided in the JSON data for the order in the form of a dictionary with the target states as key and as value another dictionary with the key ``href`` and the corresponding URL as value.

See the example script 

