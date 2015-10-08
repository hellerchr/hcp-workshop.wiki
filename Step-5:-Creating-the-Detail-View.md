### Task
Please implement the Detail Screen (_Detail.view.xml_, _Detail.controller.js_).
The screen should show two tabs, one for the open and one for the already done tasks. It should look like the following:

![Open](https://cloud.githubusercontent.com/assets/2712007/10375977/b2283cf2-6dfb-11e5-9498-73a63236156b.png)
![Done](https://cloud.githubusercontent.com/assets/2712007/10375978/b22919ce-6dfb-11e5-8978-746bf6bba435.png)

### Detail.view.xml
Implement the UI in the file _Detail.view.xml_ by leveraging the following UI5 Controls and their properties:
* sap.m.IconTabBar
* sap.m.IconTabFilter (property: icon)
* sap.m.List (properties: mode, includeItemInSelection, events: selectionChange)
* sap.m.StandardListItem (properties: title, selected, visible)

### Detail.controller.js
Implement _handleTaskCheckboxPress()_.
When a checkbox is selected it's changed _done_ status should be updated on the backend in respective.
Perform an http request to update the task item by leveraging the Rest util. (_PUT /{id}/task/{task_id}_)

### Help
* Have a detailed look at aggregation binding, you will need it for the sap.m.List control: [Aggregation Binding](https://openui5.hana.ondemand.com/#docs/guide/bf71375454654b44af01379a3c3a6273.html)

* You can use expression binding for the visible property on the StandardListItems: [Expression Binding](https://openui5.hana.ondemand.com/docs/guide/daf6852a04b44d118963968a1239d2c0.html)

### Links
* [Documentation: API Reference](https://openui5.hana.ondemand.com/#docs/api/symbols/sap.ui.html)
* [UI5 Explored](https://openui5.hana.ondemand.com/explored.html)
* [UI5 IconExplorer](https://openui5.hana.ondemand.com/iconExplorer.html)