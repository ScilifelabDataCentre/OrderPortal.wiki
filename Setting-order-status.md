*up* [API JSON](API-JSON)

The API can be used to set the status of an order. The allowed status transitions are the same as in the web interface, and depend on the role of the account. The allowed transitions and their URLs are provided in the JSON data for the order as a dictionary with the target states as key and as value a dictionary with the key ``href`` and the corresponding URL as value.

For example, given the JSON data for an order, this Python expression is used to obtain the URL for making the transition to the ``closed`` state.

    url = data['transitions']['closed']['href']

To make the transition, use HTTP POST with an empty body to the URL. If the URL is present in the JSON for the order, then the account that obtained that JSON data has sufficient privilege.