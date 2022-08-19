This page will provide all the information you'll need to build a export using this custom node

# Export Types
There are two different export types provided in this custom node. The Export type can be changed by selecting either CSV or SQL from a radial menu at the top of the node. Specifics on both export types are outlined below

## CSV
This export type will push data from your workflow to a local directory or file share. In this mode, the node will create .csv file where specified. 

> **Note - The directory or file share will need to be configured to allow write access to the security context your GlobalAction service
> is running under*

***Export Path:***
You can specify the export destination in the Export Path field inside of the node. For the CSV export type, the path should include a filename with the .csv extension included. 

Example: C:\MyExports\Export.csv

***Delimiter:***
The delimiter field is included to allow for custom delimeters to be used in the export. This is an advanced feature and not intended for typical exports. 

> **Note - If this field is left blank, the node will default to using a comma as the delimiter*

***Include Column Headers:***
If enabled, the node will insert a row at the top of the CSV with the column names specified in the Field Mapping.

***Append To Existing:***
If enabled, the node will append new records to an existing CSV file. 

If disabled, the node will create a new file with the same name and the version appended.
Example: Export_1.csv

> **Note - When Append to Existing is enabled, it is not advised to change the order of fields in the Field Mapping. This can cause issues
> with data in existing columns*

## SQL
This export type will push data from your workflow to a local or remote SQL Server Table. In this mode, the node will create a SQL table in the specified database.

> **Note - In the context of a SQL export, the ordering of fields in the Field Mapping will be ignored*

***Connection String:***
The connection string field can be used to specify the specific SQL Server instance, database and credentials that should be used to create the export table. An example connection string has been provided below.

Example: Data Source=MyServer\SQLEXPRESS;Initial Catalog=MyDatabase;User ID=MyUser;Password=MyPassword;
***Table Name:***
The table name field can be used to specify the name of the table data should be exported to. If the name matches an existing table, the node will attempt to export data into the existing columns in said table. 

> **Note - If the name or type of the column in the target table changes, the node will create a new column with the specified column
> name*

## Field Mapping

