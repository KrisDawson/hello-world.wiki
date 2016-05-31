# Basic display-only dynamic form sample

The dynamic form plugin allows you to use all your infrastructure for form layouts and responses to also drive display-only representations of the data for locked entities or users with less permissions and so on.

##### Related JS libraries
* fwk.core.js *(required)*
* fwk.dynamicforms.js *(required)*
* fwk.listcontrols.js *(required by dynamic forms)*

##### Related .NET libraries
* MVCFramework.DynamicFormEngine *(not required for sample but should be used for any production code)*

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

