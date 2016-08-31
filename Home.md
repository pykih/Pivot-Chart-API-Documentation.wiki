# Pivot-Chart-API
A plug and play cross tabulation library in JavaScript

## Usage
Include the minified files in your app.
Copy "img" and "font" folders to your app directories and specify the path at "CrossTab.assetsPath".

## APIs

* **CrossTab.assetsPath**:
Specifies the path to the "img" and "fonts" folders.

* **CrossTab.init(options)**:
Initialises the API.<br>
_options_: 
selector: //mandatory,<br>
monitorEvents: true,<br>
monitorErrors: true,<br>
mode: "development" / "production",<br>
trackingIdentifier: //user identifier for heap tracking,<br>
data: //mandatory <br>

if using from inside an App
{
fromApp: true,
tableName: table_name,
connectionParams: connection_params,
meta_data: JSON.parse(data_set.formatted_columns)
} <br>

if using directly as standlone lib
{
url: data
} <br>


