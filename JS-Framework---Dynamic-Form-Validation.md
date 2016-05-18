# Dynamic Form Validation

Extending the dynamic forms built-in validation is possible using optional XML markup in the form configuration and one or more javascript functions. Errors will be reported the same was as mandatory and type validation errors. The samples provided **assume** you already have a test project set up for dynamic forms. All code here applies to sub forms as well.

##### Related JS libraries
* fwk.core.js *(required)*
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