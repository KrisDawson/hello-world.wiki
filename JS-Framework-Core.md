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