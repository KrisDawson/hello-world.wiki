# Dynamic Form Validation

Extending the dynamic forms built-in validation is possible using optional XML markup in the form configuration and one or more javascript functions. Errors will be reported the same was as mandatory and type validation errors. The samples provided **assume** you already have a test project set up for dynamic forms. All code here applies to sub forms as well.

##### Related JS libraries
* fwk.core.js *(required)*
* fwk.dynamicforms.js *(required)*
* fwk.listcontrols.js *(required by dynamic forms)*
* fwk.validations.js

##### Related .NET libraries
* MVCFramework.DynamicFormEngine *(required for certain parameter types)*

## Extending an existing form with a custom validation

To extend an existing form you first need to specify in your form configuration that you have a validation to add. You indicate the function to use and one or more parameters, in this case we'll invoke *myFakeValidation* and give it the *myFakeFieldGUID* field. When the validation fails the error message will be attached to the specified field just like a mandatory error would be. Next of course we need the myFakeValidation function to return true or false.

##### XML
```xml
<Form>
    <Pages>
        ...
    </Pages>
    <Lists>
        ...
    </Lists>
    <Validations>
        <Validation Function="myFakeValidation">
            <Parameter FieldGUID="myFakeFieldGUID" ErrorMessage="I can't believe it's not butter!" />
        </Validation>
    </Validations>
</Form>
```

##### JavaScript
*Note that when a field is provided to a validation function it is a JSON object with Type and Value*
```javascript
function myFakeValidation(fieldToValidate) {
    return fieldToValidate.Value == "butter";  //only return true (valid) if the value is butter
}
```

## Using a *namespaced* function and server-side date parameter

The validation system supports using validation functions that are in a namespace, such as some validations in $.fwkValidations.*. Also, it's well known, that JavaScript has horrible date support. The idea of adding or subtracting time from a current date seems easy but if you don't account for daylight savings time and whether or not you'll end up switching month or year from the current date you won't get a valid value out. So the business objects for dynamic form in the middle tier support a special chunk of XML syntax for a date parameter.

##### XML
```xml
<Form>
    <Pages>
        ...
    </Pages>
    <Lists>
        ...
    </Lists>
    <Validations>
        <Validation Function="$.fwkValidations.dateLessThan">
            <Parameter FieldGUID="date1" ErrorMessage="Your birth date must be at least 20 years ago" />
            <!-- REQUIRES the mvc framework middle-tier to get the date (js doesn't support this easily) will spit out json as if the XML was <Parameter StaticValue="1996-05-16" Type="Date" />. -->
            <CurrentDate AddYears="-20" /> 
        </Validation>
    </Validations>
</Form>
```

## Excluding a field from validation *display*
You can pass multiple fields to a function and give each one the same or a different error message. If you want to exclude one of the fields from being displayed (that is, the field doesn't get a validation error added to it) you can leave the message blank.

##### XML
```xml
<Form>
    <Pages>
        ...
    </Pages>
    <Lists>
        ...
    </Lists>
    <Validations>
        <Validation Function="$.IMightBeAMethod">
            <Parameter FieldGUID="guid1" ErrorMessage="I'm a message that will show up on this field only" />
            <Parameter FieldGUID="guid2" ErrorMessage="I'm for guid2!" />
            <Parameter FieldGUID="guid3" /> <!-- passed to function as third parameter but not given a validation error if the function returns false -->
        </Validation>
    </Validations>
</Form>
```