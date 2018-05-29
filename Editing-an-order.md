A order can be edited by POST of JSON data containing the fields to change. In principle, the data to send should look like a subset of the full JSON representation of an order.

Fields that are not included in the data are not touched. Only fields present in the form for the order can be set, and only when the authorized user is allowed to do so.

In addition to the fields, the title, tags and history of an order can also be set via the API.

See the example script api_edit_order.py for more information.