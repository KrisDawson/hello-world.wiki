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