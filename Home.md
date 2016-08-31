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


<a name="init"></a> **CrossTab.init(**_options_**)**. 
Initialises the API.
```javascript
options : { 
	selector: The <div> to load pivot-chart,
	monitorEvents: true,
	monitorErrors: true,
	mode: "development" \ "production",
	trackingIdentifier: //user identifier for heap tracking,
	if using from inside an App 
		{ 
		fromApp: true, 
		tableName: table_name, 
		connectionParams: connection_params, 
		meta_data: JSON.parse(data_set.formatted_columns) 
		} 
	if using directly as standlone lib 
		{ 
		url: data 
		}
	showSaveButton: true //to show save button, 
	onSaveClick: //callback for save button, 
	customTabName: "New Tab" // custom tab name, 
	addTabCallback: //callback when new tab is added returns blank div so user can add custom content, 
	customMainTabName: "My Data Cards" // custom main tab name, 
	mainTabCallback: //callback when main tab is clicked, returns a blank div if it is not present and return the div so user can add custom content 
	displayColumn: displayColumnOrNot, 
	callbackForNewTab: // when a tab is added it return the reference of the new tab which gets added in tab bar, 
	switchTabCallback: //callback for tab switch, 
	onNoDataCallback: //callback when no data is present in dataset, 
	onNoDataCallbackParams: //parameters for above callback 
}
```

 <a name="load"></a>**CrossTab.loadSavedView(**_options_**)**.
Opens a saved chart.
```javascript
_options_: {
	selector: //mandatory, 
	view: //saved view object, 
	showSaveButton: //same as init, 
	onSaveClick: //same as init, 
	customTabName: //same as init, 
	addTabCallback: //same as init, 
	customMainTabName: //same as init, 
	mainTabCallback: //same as init,
	displayColumn: //same as init, 
	callbackForNewTab: //same as init, 
	switchTabCallback: //same as init  
}
```

<a name="save"></a>**CrossTab.saveActiveTab()**. 
Saves the snapshot of a chart. 
```javascript
_result object_: {
{ 
	view : { 
		"title" : //tab title, 
		"view_type": //tab viz type, 
		"scratchpad": //scratchpad content, 
		"pykquery_object": //crosstab data config object  
		} 
}
```