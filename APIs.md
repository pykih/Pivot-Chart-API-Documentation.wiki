## APIs

* **CrossTab.assetsPath**:
Specifies the path to the "img" and "fonts" folders.

* **CrossTab.init(options)**:
Initialises the API.<br>
_`options`_`: {`<br>
&nbsp;&nbsp;`selector: //mandatory,`<br>
&nbsp;&nbsp;`monitorEvents: true,`<br>
&nbsp;&nbsp;`monitorErrors: true,`<br>
&nbsp;&nbsp;`mode: "development" / "production"`,<br>
&nbsp;&nbsp;`trackingIdentifier: //user identifier for heap tracking,`<br>
&nbsp;&nbsp;`data: //mandatory` <br>
&nbsp;&nbsp;`if using from inside an App`
&nbsp;&nbsp;`{`
&nbsp;&nbsp;`fromApp: true,`
&nbsp;&nbsp;`tableName: table_name,`
&nbsp;&nbsp;`connectionParams: connection_params,`
&nbsp;&nbsp;`meta_data: JSON.parse(data_set.formatted_columns)`
&nbsp;&nbsp;`} <br>`
&nbsp;&nbsp;`if using directly as standlone lib`
&nbsp;&nbsp;`{`
&nbsp;&nbsp;`url: data`
&nbsp;&nbsp;`}` <br>
&nbsp;&nbsp;`showSaveButton: true //to show save button,`
&nbsp;&nbsp;`onSaveClick: //callback for save button,`
&nbsp;&nbsp;`customTabName: "New Tab" // custom tab name,`
&nbsp;&nbsp;`addTabCallback: //callback when new tab is added returns blank div so user can add custom content,`
&nbsp;&nbsp;`customMainTabName: "My Data Cards" // custom main tab name,`
&nbsp;&nbsp;`mainTabCallback: //callback when main tab is clicked, returns a blank div if it is not present and return the div so user can add custom content`
&nbsp;&nbsp;`displayColumn: displayColumnOrNot,`
&nbsp;&nbsp;`callbackForNewTab: // when a tab is added it return the reference of the new tab which gets added in tab bar,`
&nbsp;&nbsp;`switchTabCallback: //callback for tab switch,`
&nbsp;&nbsp;`onNoDataCallback: //callback when no data is present in dataset,`
&nbsp;&nbsp;`onNoDataCallbackParams: //parameters for above callback`
&nbsp;`}`

* **CrossTab.loadSavedView(options)**: Opens a saved chart
_`options`_`: {`<br>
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
switchTabCallback: //same as init <br>
} <br>

* **CrossTab.saveActiveTab()**: Saves the snapshot of a chart.<br>
_`result object`_`: {`<br>
result object:
{
	view : {
		"title" : //tab title,
		"view_type": //tab viz type,
		"scratchpad": //scratchpad content,
		"pykquery_object": //crosstab data config object
		}
}




