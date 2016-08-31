# Pivot-Chart-API
A plug and play cross tabulation library in JavaScript

* [Getting Started](#getting-started)
* [APIs](#apis)

## Getting Started
* Include the minified files in your app.
* Copy "img" and "font" folders to your app directories and specify the path at "**CrossTab.assetsPath**".

## APIs

* **CrossTab.assetsPath** : Specifies the path to the "img" and "fonts" folders.
* **[CrossTab.init(_options_)](#init)**
* **[CrossTab.loadSavedView(options)](#load)**
* **[CrossTab.saveActiveTab()](#save)** 


<a name="init"></a> **CrossTab.init(**_options_**)**. <br>
Initialises the API. <br>
`options : {` <br>
&nbsp;&nbsp;`selector: The <div> to load pivot-chart,`<br>
&nbsp;&nbsp;`monitorEvents: true,`<br>
&nbsp;&nbsp;`monitorErrors: true,`<br>
&nbsp;&nbsp;`mode: "development" / "production"`,<br>
&nbsp;&nbsp;`trackingIdentifier: //user identifier for heap tracking,`<br>
&nbsp;&nbsp;`if using from inside an App` <br>
&nbsp;&nbsp;&nbsp;&nbsp;`{` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`fromApp: true,` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`tableName: table_name,` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`connectionParams: connection_params,` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`meta_data: JSON.parse(data_set.formatted_columns)` <br>
&nbsp;&nbsp;&nbsp;&nbsp;`}` <br>
&nbsp;&nbsp;`if using directly as standlone lib` <br>
&nbsp;&nbsp;&nbsp;&nbsp;`{` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`url: data` <br>
&nbsp;&nbsp;&nbsp;&nbsp;`}` <br>
&nbsp;&nbsp;`showSaveButton: true //to show save button,` <br>
&nbsp;&nbsp;`onSaveClick: //callback for save button,` <br>
&nbsp;&nbsp;`customTabName: "New Tab" // custom tab name,` <br>
&nbsp;&nbsp;`addTabCallback: //callback when new tab is added returns blank div so user can add custom content,` <br>
&nbsp;&nbsp;`customMainTabName: "My Data Cards" // custom main tab name,` <br>
&nbsp;&nbsp;`mainTabCallback: //callback when main tab is clicked, returns a blank div if it is not present and return the div so user can add custom content` <br>
&nbsp;&nbsp;`displayColumn: displayColumnOrNot,` <br>
&nbsp;&nbsp;`callbackForNewTab: // when a tab is added it return the reference of the new tab which gets added in tab bar,` <br>
&nbsp;&nbsp;`switchTabCallback: //callback for tab switch,` <br>
&nbsp;&nbsp;`onNoDataCallback: //callback when no data is present in dataset,` <br>
&nbsp;&nbsp;`onNoDataCallbackParams: //parameters for above callback` <br>
&nbsp;`}` <br>

 <a name="load"></a>**CrossTab.loadSavedView(**_options_**)**.<br>
Opens a saved chart. <br>
_`options`_`: {`<br>
&nbsp;&nbsp;`selector: //mandatory,` <br>
&nbsp;&nbsp;`view: //saved view object,` <br>
&nbsp;&nbsp;`showSaveButton: //same as init,` <br>
&nbsp;&nbsp;`onSaveClick: //same as init,` <br>
&nbsp;&nbsp;`customTabName: //same as init,` <br>
&nbsp;&nbsp;`addTabCallback: //same as init,` <br>
&nbsp;&nbsp;`customMainTabName: //same as init,` <br>
&nbsp;&nbsp;`mainTabCallback: //same as init,`<br>
&nbsp;&nbsp;`displayColumn: //same as init,` <br>
&nbsp;&nbsp;`callbackForNewTab: //same as init,` <br>
&nbsp;&nbsp;`switchTabCallback: //same as init` <br> 
&nbsp;&nbsp;`}` <br>

<a name="save"></a>**CrossTab.saveActiveTab()**. <br>
Saves the snapshot of a chart. <br>

_`result object`_`: {`<br>
&nbsp;&nbsp;`{` <br>
&nbsp;&nbsp;	`view : {` <br>
&nbsp;&nbsp;&nbsp;&nbsp;		`"title" : //tab title,` <br>
&nbsp;&nbsp;&nbsp;&nbsp;		`"view_type": //tab viz type,` <br>
&nbsp;&nbsp;&nbsp;&nbsp;		`"scratchpad": //scratchpad content,` <br>
&nbsp;&nbsp;&nbsp;&nbsp;		`"pykquery_object": //crosstab data config object`  <br>
&nbsp;&nbsp;&nbsp;&nbsp;		`}` <br>
&nbsp;&nbsp;`}` <br>




