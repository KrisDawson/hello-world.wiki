The check list plugin allows you to create lists of checkboxes based on JSON data sources. Minimally you need to provide a container to place the list in, a list of items and a unique group name (to support <label for... so tablet users can click on the label to click the checkbox).

## Basic usage

```javascript
$(document).ready(function () {
	var checklist = new $.fn.fwkDynamicCheckboxList({
		Config: {
			Items: [
				{ Label: "My first item", Value: "1", Tooltip: undefined },
				{ Label: "Second", Value: "2", Tooltip: undefined },
				{ Label: "Third", Value: "3", Tooltip: undefined },
				{ Label: "Fourth", Value: "4", Tooltip: undefined }
			]
		},
		GroupName: "FirstCheckList"
	});

	checklist.Initialize($("#checkboxcontainer"));
});
```

## Getting the selected values

Use the GetSelectedValues function on the instance of the plugin for the checkbox list you want values from to get an array of the selected values.

```javascript
$(document).ready(function () {
	var checklist = new $.fn.fwkDynamicCheckboxList({
		Config: {
			Items: [
				{ Label: "My first item", Value: "1", Tooltip: undefined },
				{ Label: "Second", Value: "2", Tooltip: undefined },
				{ Label: "Third", Value: "3", Tooltip: undefined },
				{ Label: "Fourth", Value: "4", Tooltip: undefined }
			]
		},
		GroupName: "FirstCheckList"
	});

	checklist.Initialize($("#checkboxcontainer"));
	$("#checkboxcontainer").data("fwkchecklist", checklist);
});

function GetValues() {
	var selectedValues = $("#checkboxcontainer").data("fwkchecklist").GetSelectedValues();
	debugger; //selectedValues should be an array of the values of the items selected (0 length array for no selection)
}
```

## Setting the selected values

To set the selected values from code pass an array of the values to select to the SetSelectedValues function of the plugin instance.

```javascript
function SetValues() {
	var selectedValues = ["1", "3"];
	$("#checkboxcontainer").data("fwkchecklist").SetSelectedValues(selectedValues);
}
```

## Clearing the selected values

```javascript
function ClearValues() {
	$("#checkboxcontainer").data("fwkchecklist").SetSelectedValues([]);
}
```

## Options

| Name | Type | Notes |
| --- | --- | --- |
|     Config | *(json)* | The configuration that describes the list to create. |
| GroupName | *(string)* | A globally unique name to give to the list, used to support linking the label with the checkbox so that user's can click either the label or checkbox to select an item.
|     ContainerClass | *(string)* | One or more css classes to assign to the element wrapping the entire list. |
| CheckboxContainerClass | *(string)* | One or more css classes to assign to the element wrapping a single checkbox and label. |
|     InputElementClass | *(string)* | One or more css classes to assign to the checkbox element. |
| LabelClass | *(string)* | One or more css classes to assign to a checkbox's label. |

## List Configuration

| Name | Type | Notes |
| --- | --- | --- |
|     DataAttributes | *(json)* | An optional array of data- attributes, each item should be in the form of { Name: "", Value: "" } |
| Items | *(json)* | A mandatory array containing the items to render, each item should be in the form of { Label: "", Value: "", Tooltip: "" }; the item object also supports the DataAttributes array.