# Documentation
This page will provide all the information you'll need to build an export using this custom node

# Export Types
There are two different export types provided in this custom node. The Export type can be changed by selecting either CSV or SQL from a radial menu at the top of the node. Specifics on both export types are outlined below

## CSV
This export type will push data from your workflow to a local directory or file share. 
**Note - The directory or file share will need to be configured to allow write access to the security context your GlobalAction service is running under* 

**Export Path**

In this mode, the node will create .csv file where specified. You can specify the path in the Export Path input inside of the node. For the CSV export type, the path should include a filename with the .csv extension included. 

Example: C:\MyExports\Export.csv

**Delimiter**

The delimiter field is included to allow for custom delimiters to be used in the export. This is an advanced feature and not intended for typical exports. 
**Note - If this field is left blank, the node will default to using a comma as the delimiter*

**Include Column Headers**

If enabled, the node will insert a row at the top of the CSV with the column names specified in the Field Mapping.

**Append To Existing**

If enabled, the node will append new records to an existing CSV file. If disabled, the node will create a new file with the same name and the version appended.

Example: Export_1.csv
## SQL
WIP
# Field Mapping
WIP