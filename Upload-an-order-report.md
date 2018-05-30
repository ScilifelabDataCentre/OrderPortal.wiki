A report for an order can be uploaded by doing a PUT to the order report URI with the report content file as request body.

The content type (MIME type) of the data is recorded with the report. If it is ``text/html`` or ``text/plain``, the content will be display in-line in the user's browser. Otherwise the content will be downloaded as a file to the user's browser when the report button is clicked.

For an example upload script, see [api_upload_report.py](../blob/master/orderportal/scripts/api_upload_report.py).