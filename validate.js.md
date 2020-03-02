# JavaScript

## Overview

Validate provides three interfaces that an author can use when setting up client-side validation on a form. `validate.rules`, `validate.form` and `validate.field` each play an important role in delivering a flexible client-side validation system.

## validate.rules
The `validate.rules` interface method is a controller that determines three key factors; which form to select (`string` parameter), which fields to validate (`json` parameter) and the how to handle the validation logic (`function` parameter).

```js
/*
validate.rules(string, json, function);
*/

validate.rules("sign-up-form", {
    "sign-up": [
        {
            id: "FirstName",
            message: {
                id: "FirstNameMessage",
                invalid: "Please enter a valid first name"
            }
        },
        {
            id: "LastName",
            message: {
                id: "LastNameMessage",
                invalid: "Please enter a valid last name"
            }
        }
    ]
}, function (form) {
    form.select("sign-up", function (field) {
        field.on("blur", function () {
            field.isInvalid(field.message.invalid);
        });
    });
});
```

| Property     | Description                                                                             | Example                                  |
| ------------ | --------------------------------------------------------------------------------------- | ---------------------------------------- |
| `string`      | This represents the HTML id attribute of the form element itself.                       | `sign-up`       |
| `json`       | This represents a JSON array of fieldsets where each array contains a collection of objects where each object represents an individual field.                | `{fielset: [{id: field}]}` |
| `function` | This represents a callback function where the validation logic can be handled by the author. The callback function provides one argument (optionally named `form`) where the author can access all available methods in the `validate.form` interface. | `function (form) {}`                      |


### JSON Data Structure
The above example JSON that's provided in `validate.rules` method demonstrates the format that the interface expects. Each top-level value in the JSON must be an `array` containing at least one anonymous `object`. 

By design, each array represents a fieldset where each object in the array represents an individual field. If a form has multiple fieldsets, each array can identify each fieldset in that form.

However, an alternative approach to labeling the arrays is after the types of form controls the form contains. For example, if a form contains a myriad of text inputs, phone inputs and email inputs, the author may label the arrays as "text", "phone" and "email" and then organize each object into their appropriate array. By this design, an author can perform common validation rules to each type of form control.

```js
/*
    "GroupName": [
        {
            id: "InputId",
            message: {
                id: "InputIdMessage"
            }
        }
    ]
*/
```
For each object, an `id` key is required along with it's `string` value and an `message` key is required along with it's `object` value. 

1. The `id` represents the `string` name of the form control's HTML id value. If the id name is accessible in the Document Object Model, the validate API will query the element by the provided id and create an `element` key with that `node` as it's value.
2. The `message` represents a collection of different validation messages that an author can define for any written validation test. Optionally, defining an `id` key along with a `string` value that represents an HTML element with an id will allow the validate API to query that element and create an `element` key with that `node` as it's value, similar to #1.



## validate.form
The `validate.form` interface method applies an object of author-defined properties and methods to the form object where it can be accessed in the `validate.rules` interface's callback function.

```js
/*
    validate.form(object);
*/

validate.form({
    customMethod: function () {
        console.log(this); 
        /*
        `this` refers to the top-level object:
        {
            elements: {
                form: form#sign-up,
                fieldset: {
                    "sign-up": Array
                }
            },
            __proto: {
                `this` has access to all defined properties & methods in the validate.form interface
            }
        }
        */
    }
});
```

| Property     | Description                                                                             | Example                                  |
| ------------ | --------------------------------------------------------------------------------------- | ---------------------------------------- |
| `select`      | This method takes in a `string` argument, representing the fieldset name from the JSON data structure and returns the array associated with the fieldset or returns itself, the form object. An optional callback function can be defined where each object, named as `field` can be accessed to perform validation logic.                      | `form.select("sign-up", function (field) {})`       |
| `from`       | This method takes in a `string` argument, representing the fieldset from the JSON data structure and returns a single object that is associated with the field id, after invoking `select` with the field id as the argument, or returns itself, the form object. An optional callback function can be defined where `field` can be accessed to perform specific validation logic.               | `form.select("FirstName").from("sign-up", function (field) {})` |
| `compare` | This method takes two form control elements as separate arguments and an optional callback function where the author can define the comparison rule. | `form.compare(element1, element2, callback)`                      |
| `onSubmit` | This method attaches the `submit` event listener and invokes a custom callback function. | `form.onSubmit(callback)`                      |

## validate.field
The `validate.field` interface method applies an object of author-defined properties and methods to the individual field object where it can be accessed in the `validate.rules` interface's callback function.

```js
/*
    validate.field(object);
*/

validate.field({
    customMethod: function () {
        console.log(this);
        /*
        `this` refers to each field within a fieldset object.
        For instance:
        {
            id: "FirstName",
            message: {
                id: "LastNameMessage",
                invalid: "Please enter a valid last name",
                element: span#LastNameMessage
            },
            element: input#FirstName,
            __proto: {
                `this` has access to all defined properties & methods in the validate.field interface
            }
        }
        */
    }
});
```

| Property     | Description                                                                             | Example                                  |
| ------------ | --------------------------------------------------------------------------------------- | ---------------------------------------- |
| `on`      | This method takes in a `string` argument, representing the event listener name and a callback function to invoke. This method also invokes it's sibling method `clearMessage` first, then the callback next, and finally the sibling method `postMessage`.                     | `field.on("blur", function (field) {})`       |
| `clearMessage`       | This method removes the `form__error` CSS class from the current input and sets the custom validity message to a blank `string`.               | `field.clearMessage()` |
| `postMessage` | This method determines if the current input element's validity state is invalid before adding the `form__error` CSS class along with setting an `aria-label` attribute's value to the validation message and setting the element from the `message` object's text content to the validation message. | `field.postMessage()`                      |
| `isInvalid` | This method checks the current input elements pattern mismatch value and then sets the custom validity message to a `response` string parameter. | `field.isInvalid(field.message.invalid)`                      |
| `matches` | This method takes in a `field` object and checks it's value against the current input element's value for strict equality. If the condition fails, the current input element's validity message is set to a `response` string parameter. If the condition passes, both the current input element and the field element's will invoke the `clearMessage` method. | `field.matches(field1, response)`                      |