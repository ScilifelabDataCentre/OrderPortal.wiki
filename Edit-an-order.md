An order can be edited by POST of JSON data containing the fields to change. In principle, the data to send should look like a subset of the full JSON representation of an order.

Fields that are not included in the data are not touched. Only fields present in the form for the order can be set, and only when the current user is allowed to do so. Attempts to set other fields will be silently ignored.

In addition to the fields, the title, tags and history of an order can also be set via the API.

**NOTE**: setting history explicitly should be done with care, so as to avoid fake data in the history. The point of the history is to show when status changes happened without having to go through the entire log of the order.

For an example order edit script, see [api_edit_order.py](../blob/master/orderportal/scripts/api_edit_order.py).