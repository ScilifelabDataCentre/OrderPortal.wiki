A report for an order can be uploaded by doing a PUT to the order report URI with the report content file as request body. The content type (MIME type) of the data is recorded with the report. If it is ``text/html`` the content will be display in-line in the browser, otherwise a file will be downloaded when the report button is clicked.

