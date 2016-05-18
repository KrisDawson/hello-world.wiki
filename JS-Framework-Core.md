$.fn.fwkIsUndefinedOrEmpty

`var myVariable;

if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert('You won't see this alert, myVariable is undefined');
myVariable = '';
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert('You won't see this alert, myVariable is empty');
myVarible = 'hello world';
if ($.fn.fwkIsUndefinedOrEmpty(myVariable) !== true) alert('You WILL see this alert');``