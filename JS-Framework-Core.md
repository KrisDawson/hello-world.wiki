# .fwkIsUndefinedOrEmpty()

**Description:** Determines if the provided argument is undefined or an empty string. Returns *true* if this is the case otherwise it returns *false*.

```javascript
var myVariable;
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert("You won't see this alert, myVariable is undefined");

myVariable = "";
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert("You won't see this alert, myVariable is empty");

myVarible = "hello world";
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert("You WILL see this alert");
```

# .fwkOtherStuff
...
...
...

```xml
<sometestxml>
</sometestxml>
```