[API JSON](API-JSON)

An example script that gets all data about an order in JSON format is provided here: [api_get_order.py](../blob/master/orderportal/scripts/api_get_order.py). The data obtained is the same as one gets by clicking the JSON link in the upper right corner of the order's web page.

One should note that the order can always be identified by its IUID. If the site has enabled identifiers (which typically look like XYZ001012), then it is possible to use that identifier instead of the IUID for this particular case. In most other cases, the IUID must be used in the URL.