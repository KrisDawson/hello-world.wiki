# .fwkIsUndefinedOrEmpty(string)

**Description:** Determines if the provided argument is undefined or an empty string. Returns *true* if this is the case otherwise it returns *false*.

```javascript
var myVariable;
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert("You won't see this alert, myVariable is undefined");

myVariable = "";
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert("You won't see this alert, myVariable is empty");

myVarible = "hello world";
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert("You WILL see this alert");
```

# .fwkSelectorIsEmpty(jqueryObject)

**Description:** This method is used to determine if the provided argument is a jquery object and if so if it has a length of at least 1 (so at least one element was matched by the selector of the object). If neither is true *false* is returned otherwise true is returned.

```html
<div id="FormContainer">

</div>

<script type="text/javascript">
	$(document).ready(function () {
		if ($.fn.fwkSelectorIsEmpty("clearly a string") === true) alert("One"); //you will see this, a string is not a jquery object
		if ($.fn.fwkSelectorIsEmpty(undefined) === true) alert("Two"); //you will see this, undefined is not a jquery object
		if ($.fn.fwkSelectorIsEmpty($("#FormContainer")) === true) alert("Three"); //you will NOT see this
		if ($.fn.fwkSelectorIsEmpty($("#MindReaderContainer")) === true) alert("Four"); //you will see this, no elements found by a valid jquery object
	});
</script>
```

# .fwkExecuteFunction(string, [0..*]arguments)

This method is used to invoke a javascript function on the client's browser without having to use the eval function (similar to code evaluation in SQL). This allows us to create a more secure method of invoking custom code and also allows us to avoid any sandbox issues that might arise from eval. A function name should be passed in fully qualified by namespace (most global functions have no namespace, jquery functions do for example) and then 0 or more arguments that should be mirrored over to the function being invoked. fwkExecuteFunction will return whatever value was returned from the invoked function.

```javascript
<script type="text/javascript">
	function InvokeAnAlert(message) {
		if (message == undefined) {
			alert("Give me a message!");
		} else {
			alert(message);
		}
	}

	$(document).ready(function () {
		$.fn.fwkExecuteFunction("InvokeAnAlert"); //will see the "no message" alert
		$.fn.fwkExecuteFunction("InvokeAnAlert", "Hello world"); //will see hello world in an alert

		var anArray = ["one", "two"];
		if ($.fn.fwkExecuteFunction("$.isArray", anArray) === true) alert("It's an array"); //will see the alert
	});
</script>
```