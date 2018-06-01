An order can be created by POST of JSON data containing the IUID of the relevant form, and optionally a title. The returned data will contain the full representation of the newly created order, which will contain no data for the fields.

It is not possible to set any initial values of the fields using this call. You will have to set the field values  using a separate edit (see [Edit an order](Edit-and-order))

For an example order create script, see [api_create_order.py](../blob/master/orderportal/scripts/api_create_order.py).