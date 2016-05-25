The framework provides a wrapper for javascript console commands that will allow you to embed debugging information in your javascript without adding overhead to the execution of your scripts for the client browser. How? The logging is set up to be sent to empty functions (essentially passing your message to null) *unless* debugging has been explicitly turned on. For instance you could turn debugging on in your layout cshtml only if a certain value is present in your web.config. The plugin also ensures that the proper stack trace info is preserved so that you can use the console of the browser to step into the exact spot you called for a log to be made and *not* into the wrapper itself.

##### Related JS libraries
* fwk.core.js *(required)*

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