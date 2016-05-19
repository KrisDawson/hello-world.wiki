The check list plugin allows you to create lists of checkboxes based on JSON data sources. Minimally you need to provide a container to place the list in, a list of items and a unique group name (to support <label for... so tablet users can click on the label to click the checkbox).

### Basic usage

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