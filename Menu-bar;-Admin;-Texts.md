[Documentation](Documentation); [Menu bar](Menu-bar); [Admin](Menu-bar;-Admin)

The pages reached from the Texts pull-down menu are used to edit various texts in the OrderPortal system.

When the OrderPortal system is initialized during install using the script `init_database.py`, the texts are read from the file given by the settings YAML file variable INITIAL_TEXTS_FILENAME and stored in the database. From then on, the texts can be edited by the admins.

All texts are formatted using Markdown before displayed, which allows including lists, images and links.

The texts are as follows:

* **about**: The content of the `/about` page. Should describe the facility, e.g. purpose, organisation and financing.
* **contact**: The content of the `/contact` page. Should contain contact information for the facility.
* **general**: The content of the bottom panel of the home page. May contain general information about the web site and the facility.
* **header**: The content of the header section of the home page. Often used for a brief description of the portal, and/or status messages or news of general interest.
* **help_datatypes**: Text for the pop-up help window explaining which datatypes are available for form fields.
* **password**: The explanatory text on the page for setting a new password.
* **register**: The explanatory text on the page for registering a new account.
* **registered**: The text on the page confirming that an account registration has been received.
* **reset**: The explanatory text on the page for resetting the password of an account.
