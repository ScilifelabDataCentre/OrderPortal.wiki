[API JSON](API-JSON)

The API can be used to set the status of an order. The allowed status transitions are the same as in the web interface, and depend on the role of the account. The allowed transitions and their URLs are provided in the JSON data for the order. The URLs are provided in a dictionary with the target states as key and as value another dictionary with the key ``href`` and the corresponding URL as value.

First, obtain the JSON data for the order:

    headers =  {'X-OrderPortal-API-key': '5fa35b9f880e49a984b60108b2af03d9'}

    url = 'http://your.domain.org/api/v1/order/91ae8130006447628e5b192b1dcd8f00'
    response = requests.get(url, headers=headers)
    data = response.json()

Next, pick out the URL for the status transition you wish to perform, and do a HTTP POST to it with an empty body:

    url = data['transitions']['closed']['href']
    response = requests.post(url, headers=headers)

The response contains the JSON for the order.
