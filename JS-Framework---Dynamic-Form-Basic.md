# Basic dynamic form sample
The dynamic form plugin allows a large number of configuration options, the best way to get used to the form is to set up a basic page with a form and begin to work with the settings. This sample will create a simple form with a couple of fields with two different types of list controls. The JSON supplied to the dynamic form will typically come from a web service or action and in fact there is a bunch of middle-tier objects that will handle setting the layout values for cells appropriately to handle wrapping on multiple resolutions, but ultimately use of the form boils down to this basic set of configurations and functions.

##### Related JS libraries
* fwk.core.js *(required)*
* fwk.dynamicforms.js *(required)*
* fwk.listcontrols.js *(required by dynamic forms)*

##### Related .NET libraries
* MVCFramework.DynamicFormEngine *(not required for sample but should be used for any production code)*

### HTML and CSS

```html
<style>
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

<button onclick="LookAtValues();">Look at values</button>
<button onclick="CheckValidationResult();">Check validation</button>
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
	var options = {
		Config: formConfiguration,
		UseDateInput: false, //in an MVC cshtml form you would bind this to IsMobile (turn input type=date on for tablets and phones etc)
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

### Functions for the two test buttons

```javascript
function LookAtValues() {
	var values = $("#FormContainer").data("fwkDynForm").GetFormValues();
	alert(JSON.stringify(values));
}

function CheckValidationResult() {
	var result = $("#FormContainer").data("fwkDynForm").ValidateForm();
	alert(JSON.stringify(result));
}
```