# How to schedule Auto-Graphics MARC harvesting for a new customer

1. First, you will need to ask the customer to create a user in their Auto-Graphics administration that has access to the cataloging functions.  They will need to provide the username and password for this user, along with the URL to their Auto-Graphics ILS.

2. Log in to **as-ftpholdharve**.

3. Navigate to C:\tasks\scripts\

4. For each day you want the harvest to occur, find the corresponding .bat file, and EDIT it, adding this line to the bottom, replacing the values as described below:

```
C:\perl64\bin\perl.exe C:\tasks\scripts\autographics\autographics.pl --cuid LPAR --cusrvr sql007 --host lpar-verso.auto-graphics.com --udbid 126 --adminUser EBSCO --adminPass secret --ftpUser EBSCO --ftpPass secret
```

| Parameter        | Description |
|-------------|---------------------------------------------------------------------------------------------------------------------------|                                                                                                                     
|--adminUser |        Auto-Graphics admin username (required – provided by customer) |
|--adminPass  |           Auto-Graphics admin password (required – provided by customer) |
|--cuid        |          Auto-Graphics customer identifier (required – provided by customer, or through inspecting the ILS administrative screen*) |
|--udbid        |         Auto-Graphics database identifier (required – provided by customer, or through inspecting the ILS administrative screen*) |
|--cusrvr        |        Auto-Graphics customer server (required – provided by customer, or through inspecting the ILS administrative screen*) |
|--ftpUser        |       EBSCO FTP username (required – this is our FTP username for this catalog) |
|--ftpPass         |      EBSCO FTP password (required – this is our FTP password for this catalog) |

5. Save the file and log off.

# Inspecting the ILS administrative screen

1. Log into the customer's Auto-Graphics library website using the EBSCO admin account.

2. Click on the "Staff Dashboard" link at the top left.

3. Click on the "Export Admin" link found within the "Cat Admin" column.

4. Right click on any existing "export_..." link and inspect it with your browser's dev tools.

5. Look for the values called out in this example:

![finding customer settings](https://github.com/EBSCO-GSS/autographics-marc-export/blob/master/autographics-finding-customer-settings.png)

# Need help or have questions about these instructions?

Please contact Bill McKinney: bmckinney@ebsco.com
