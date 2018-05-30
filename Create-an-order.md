An order can be created by POST of JSON data containing the IUID of the relevant form, and optionally a title. The returned data will contain the full representation of the virgin order.

It is not possible to set the initial values of the fields using this call. This will have to be done using a separate edit (see [Edit an order](Edit-and-order))

For an example order create script, see [api_create_order.py](../blob/master/orderportal/scripts/api_create_order.py).