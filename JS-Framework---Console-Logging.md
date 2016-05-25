The framework provides a wrapper for javascript console commands that will allow you to embed debugging information in your javascript without adding overhead to the execution of your scripts for the client browser. How? The logging is set up to be sent to empty functions (essentially passing your message to null) *unless* debugging has been explicitly turned on. For instance you could turn debugging on in your layout cshtml only if a certain value is present in your web.config. The plugin also ensures that the proper stack trace info is preserved so that you can use the console of the browser to step into the exact spot you called for a log to be made and *not* into the wrapper itself.

##### Related JS libraries
* fwk.core.js *(required)*

#### Sample

```javascript
$(document).ready(function () {
	$.fn.fwkLogInfo("You won't see me, debugging hasn't been turned on"); //won't show up in console
	$.fn.fwkEnableDebugging();
	$.fn.fwkLogInfo("Hello world");
	$.fn.fwkLogWarning("Oops! This *may* be an issue"); //should have a little warning symbol
	$.fn.fwkLogError("Okay, this is an issue"); //should have an error symbol
	$.fn.fwkEnableDebugging(false); //will turn debugging back off
	$.fn.fwkLogInfo("You won't see me, debugging has been turned off"); //won't show up in console
});
```

![image of console messages](https://github.com/sfwkrisdawson/hello-world/blob/master/DebuggingMessages.PNG)

#### Using with bundle optimization

If you intend to set up your system to allow switching debug mode on/off with a web.config switch or something similar you will also need to update your bundle startup in MVC to turn optimizations on and off based on this. While the system will still *work* the bundler minifies all the code so you'll end up with most code on a single line and variable names like "a" and "c".

#### Using conditionally by screen

While you can't turn bundling of javascript on and off per screen, at least in the majority of our systems which are designed as single page applications, you can still turn this debug system on to get some additional info from dynamic forms or other plugins. Where you might use this is on a form designer when a preview is invoked. You'd wrap form initialization in one try/finally and then for other methods, like invoking validation, you'd wrap each of those calls in their own try/finally.

```javascript
$(document).ready(function () {
	try {
		$.fn.fwkEnableDebugging(); // should always be first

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
	} finally {
		$.fn.fwkEnableDebugging(false);
	}
});
```