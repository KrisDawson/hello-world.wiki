# Basic display-only dynamic form sample

The dynamic form plugin allows you to use all your infrastructure for form layouts and responses to also drive display-only representations of the data for locked entities or users with less permissions and so on. Note that a form that uses the sub-form plugin as well will work with the display only switch by default.

##### Related JS libraries
* fwk.core.js *(required)*
* fwk.dynamicforms.js *(required)*
* fwk.listcontrols.js *(required by dynamic forms)*

##### Related .NET libraries
* MVCFramework.DynamicFormEngine *(not required for sample but should be used for any production code)*

### Notes on usage

When the fields are rendered using this method each field is given a name matching the type of field it is, in the sample css below we use that to make some rather poor stylistic choices for radio and check lists.

![image of display only form](https://github.com/sfwkrisdawson/hello-world/blob/master/DisplayOnlyScreenShot.PNG)

### HTML and CSS

```html
<style>
	/* These are new */
	.fwkDisplayValue {
		color: dodgerblue;
		font-size: 8pt;
	}

	.fwkDisplayValue[name=radiolist]:before {
		content: "Selected: ";
		font-size: 7pt;
	}

	.fwkDisplayValue[name=checklist] li {
		color: orange;
	}

	.fwkEmptyDisplayValue {
		font-style: italic;
		color: lightslategray;
	}
	.fwkEmptyDisplayValue[name=radiolist]:before {
		content: "";
	}
	/* ** */

	.block {
		display: block;
	}

	.width-100 {
		width: 100% !important;
	}

	.fieldlabel {
		color: #333333;
		font-size: 9pt;
	}

	.fwk-mandatory:before {
		content: "* ";
		font-size: 13pt;
		color: #dd5a43;
	}

	.ErrorList {
		padding-left: 24px !important;
	}

		.ErrorList li {
			color: #dd5a43;
		}

	.Invalid label {
		color: red;
	}

	.tab-pane {
		display: none;
	}

		.tab-pane.active {
			display: block;
		}

	.form-section {
		margin-left: 16px;
	}

	.greenbutton {
		color: green;
	}

	.redbutton {
		color:red;
	}
</style>
<h2>BasicFormSample</h2>
<br />
<div id="FormContainer">

</div>
```

### The field configuration JSON

```javascript
var formConfiguration = {
	"MaxColumns": 12,
	"Pages": [
		{
			"Label": "First page",
			"Sections": [
				{
					"GUID": "sec1",
					"Label": "Main section",
					"Rows": [
						{
							"Cells": [
								{
									"SmallCol": 6,
									"MediumCol": 6,
									"LargeCol": 6,
									"ClearSmall": false,
									"ClearMedium": false,
									"Fields": [
										{
											"Label": "Basic input",
											"GUID": "text1",
											"ListGUID": null,
											"Type": "Text",
											"Height": -1,
											"IsMandatory": false
										},
										{
											"Label": "Radio list",
											"GUID": "radio1",
											"Type": "RadioList",
											"Height": -1,
											"IsMandatory": false,
											"ListGUID": "Guid1"
										},
										{
											"Label": "Checkbox",
											"GUID": "checkbox1",
											"Type": "Checkbox",
											"IsMandatory": false
										}
									]
								},
								{
									"SmallCol": 6,
									"MediumCol": 6,
									"LargeCol": 6,
									"ClearSmall": false,
									"ClearMedium": false,
									"Fields": [
										{
											"Label": "Check list",
											"GUID": "check1",
											"Type": "CheckList",
											"Height": -1,
											"IsMandatory": true,
											"ListGUID": "Guid1"
										}
									]
								}
							]
						}
					],
					"Sections": []
				}
			]
		}
	],
	"Lists": [
		{
			"Label": "",
			"GUID": "Guid1",
			"Items": [
				{
					"Label": "Item the first",
					"Value": "first",
					"Tooltip": null
				},
				{
					"Label": "Second",
					"Value": "second",
					"Tooltip": null
				},
				{
					"Label": "Third",
					"Value": "third",
					"Tooltip": null
				},
				{
					"Label": "Fourth",
					"Value": "fourth",
					"Tooltip": null
				}
			]
		}
	],
	"Validations": []
};
```

### Response JSON, for loading pre-existing values or defaults for a new record

```javascript
var formResponses = {
	"Responses": [
		{
			"FieldGUID": "guid1",
			"Value": "Hello world"
		},
		{
			"FieldGUID": "guid2",
			"Value": "first"
		},
		{
			"FieldGUID": "radio1",
			"Value": "second"
		},
		{
			"FieldGUID": "checkbox1",
			"Value": true
		},
		{
			"FieldGUID": "check1",
			"Value": ["first", "third"]
		}
	],
	"SectionStates": []
};
```

### Initializing the plugin and rendering

```javascript
$(document).ready(function () {
	$.fn.fwkEnableDebugging(); // should always be first

	var options = {
		Config: formConfiguration,
		/* new */
		DisplayOnly: true,
		DisplayOnlyElementClass: "fwkDisplayValue",
		DisplayOnlyEmptyValueText: "not answered",
		DisplayOnlyEmptyElementClass: "fwkEmptyDisplayValue",
		DisplayOnlyTrueText: "Yes",
		DisplayOnlyFalseText: "No",
		/* ** */
		CellClass: "form-group",
		FieldLabelClass: ["fieldlabel", "block"],
		MandatoryFieldLabelClass: "fwk-mandatory",
		SectionClass: "form-section"
	};
	
	var dynamicForm = new $.fn.fwkForm(options);
	$("#FormContainer").data("fwkDynForm", dynamicForm);
	dynamicForm.InitializeForm("#FormContainer", formResponses.Responses, formResponses.SectionStates);
});
```