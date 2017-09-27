zoiaFormBuilder is highly configurable and has many configuration options which may be customized.

| Parameter                            | Description                                  | Default        |
|:------------------------------------:|--------------------------------------------- |:--------------:|
| load (load.url, load.method)         | URL and method to load data from             | #, post        |
| save (save.url, save.method)         | URL and method to load data to               | #, post        |
| captcha                              | URL to load captcha image from               | /api/captcha   |
| items                                | Form widgets array (see below)               | []             |
| edit                                 | Edit mode                                    | false          |
| validation                           | Validation enabled                           | true           |
| html                                 | HTML Widgets Code                            | -              |
| template                             | Templates for fields and buttons             | -              |
| lang                                 | Messages text                                | -              |
| events                               | Event functions (see below)                  | -              |
| formDangerClass                      | Add class to field when validation is failed | uk-form-danger |

## HTML templates

HTML templates are used to display form widgets.

* **helpText** (help text which is shown under each field)
```html
<div class="uk-text-meta">{text}</div>
```

* **text** (text field)
```html
<div class="uk-margin-bottom"><label class="uk-form-label" for="{prefix}_{name}">{label}:</label><br><div class="uk-form-controls"><input class="uk-input {prefix}-form-field{css}" id="{prefix}_{name}" type="{type}" placeholder=""{autofocus}><div id="{prefix}_{name}_error_text" class="{prefix}-error-text" style="display:none"><span class="uk-label-danger"></span></div>{helpText}</div></div>
```

* **select** (select field)
```html
<div class="uk-margin-bottom"><label class="uk-form-label" for="{prefix}_{name}">{label}:</label><br><select class="uk-select {prefix}-form-field{css}" id="{prefix}_{name}"{autofocus}>{values}</select><div id="{prefix}_{name}_error_text" class="{prefix}-error-text" style="display:none"><span class="uk-label-danger"></span></div>{helpText}</div>
```

* **passwordConfirm** (password confirmation fields)
```html
<div class="uk-margin"><label class="uk-form-label" for="{prefix}_{name}">{label}:</label><div class="uk-flex"><div class="{prefix}-field-wrap"><input class="uk-input {prefix}-form-field" id="{prefix}_{name}" type="password" placeholder=""{autofocus}></div><div><input class="uk-input {prefix}-form-field" id="{prefix}_{name}Confirm" type="password" placeholder=""></div></div><div id="{prefix}_{name}_error_text" class="{prefix}-error-text" style="display:none"><span class="uk-label-danger"></span></div>{helpText}</div>
```

* **captcha** (captcha field)
```html
<div class="uk-margin"><label class="uk-form-label" for="{prefix}_{name}">{label}:</label><div class="uk-grid uk-grid-small"><div><input class="uk-input {prefix}-form-field {prefix}-captcha-field{css}" type="text" placeholder="" id="{prefix}_{name}"{autofocus}></div><div><div class="uk-form-controls"><img class="{prefix}-captcha-img"></div></div></div><div id="{prefix}_{name}_error_text" class="{prefix}-error-text" style="display:none"><span class="uk-label-danger"></span></div>{helpText}
```

* **buttonsWrap** (wrap code for buttons)
```html
<div class="{css}">{buttons}{html}</div></li>
```

* **button** (button HTML code)
```html
<button class="uk-button {prefix}-form-button{css}" id="{prefix}_{name}" type="{type}">{label}</button>
```

* **launcher** (launcher widget)
```html
<div class="uk-margin"><label class="uk-form-label" for="{prefix}_{name}_btn">{label}:</label><div class="uk-flex"><div id="{prefix}_{name}_val" class="{prefix}-{name}-selector" data="{data}">{value}</div><div><button class="uk-button uk-button-default" id="{prefix}_{name}_btn" type="button">{labelBtn}</button></div></div>{helpText}</div>
```

* **textarea** (textarea field)
```html
<div class="uk-margin-bottom"><label class="uk-form-label" for="{prefix}_{name}">{label}:</label><br><div class="uk-form-controls"><textarea class="uk-textarea {prefix}-form-field{css}" id="{prefix}_{name}"{autofocus}></textarea><div id="{prefix}_{name}_error_text" class="{prefix}-error-text" style="display:none"><span class="uk-label-danger"></span></div>{helpText}</div></div>
```

## Language variables

You may customize language variables according to your needs.

* **mandatoryMissing** (a required field is empty)

```
Should not be empty
```

* **tooShort** (field content is too short)

```
Too short
```

* **tooLong** (field content is too long)

```
Too long
```

* **invalidFormat** (regexp validation is failed)

```
Doesn\'t match required format
```

* **passwordsNotMatch** (passwords do not match in passwordConfirm widget)

```
Passwords do not match
```

## Events

* **onInit**

This event is fired when the form initialization is occurred. All widgets are shown to the user at this point.

* **onSaveSubmit**

This event is fired when the user submits the form (before validation).

* **onSaveValidate**

This event is fired when the user submits the form (after validation). If the onSaveValidate function returns `__stop`, the AJAX request won't be done.

* **onSaveSuccess(res)**

This event is fired when the AJAX request (save) was successful. `res` variable contains response got from server.

* **onSaveError(res)**

This event is fired when the AJAX request (save) has been failed. `res` variable contains response got from server.

* **onLoadStart**

This event is fired when loadData() function is called.

* **onLoadSuccess(res)**

This event is fired when loadData() was successful. `res` variable contains response got from server.

* **onLoadError(jqXHR, exception)**

This event is fired when loadData() request was failed. `jqXHR` and `exception` variables are containing error data.

## Templates for fields and buttons

You can add additional HTML code to wrap widgets and buttons. The defaults are:

```javascript
template: {
    fields: '{fields}',
    buttons: '{buttons}'
}
```

## Widgets

The widgets are the form fields and buttons which are used to build forms.

### text, email, password

Input fields of the corresponding type (either text, e-mail or password).

```javascript
fieldname: { // unique field name
   label: "", // Label
   css: "", // additional CSS classes (optional)
   autofocus: false, // auto focus the field (false/true)
   helpText: "", // help text (optional)
   validation: {}, // Validation object (optional)
   type: "text" // "text", "email" or "password"
}
```

### select

Select box.

```javascript
fieldname: { // unique field name
   label: "", // Label
   css: "", // additional CSS classes (optional)
   autofocus: false, // auto focus the field (false/true)
   helpText: "", // help text (optional)
   validation: {}, // Validation object (optional)
   values: ['value1': 'Value 1', 'value2': 'Value 2'] // Array of values
   type: "select"
}
```

### passwordConfirm

Password confirmation (two password fields which should match each other).

```javascript
fieldname: { // unique field name
   label: "", // Label
   css: "", // additional CSS classes (optional)
   autofocus: false, // auto focus the field (false/true)
   helpText: "", // help text (optional)
   validation: {}, // Validation object (optional)
   type: "passwordConfirm"
}
```

### captcha

Captcha field (display captcha image and text field).

```javascript
fieldname: { // unique field name
   label: "", // Label
   css: "", // additional CSS classes (optional)
   autofocus: false, // auto focus the field (false/true)
   helpText: "", // help text (optional)
   validation: {}, // Validation object (optional)
   type: "captcha"
}
```

### textarea

Text area field.

```javascript
fieldname: { // unique field name
   label: "", // Label
   css: "", // additional CSS classes (optional)
   autofocus: false, // auto focus the field (false/true)
   helpText: "", // help text (optional)
   validation: {}, // Validation object (optional)
   type: "textarea"
}
```

### launcher

Displays a value with a button to the right, can be used as modal window launcher to select a value.

```javascript
fieldname: { // unique field name
   label: "", // Label
   labelBtn: "", // Button label
   data: "", // Data
   value: "", // Value
   css: "", // additional CSS classes (optional)
   autofocus: false, // auto focus the field (false/true)
   helpText: "", // help text (optional)
   type: "textarea"
}
```

### buttons

One or more form buttons.

```javascript
fieldname: { // unique field name
   css: "", // additional CSS classes (optional)
   html: "", // additional HTML code (optional)
   type: "buttons",
   buttons: []
}
```

`buttons` contains an array of your button objects like: 

```javascript
{
   name: 'btn1', // Button name
   label: 'Button 1', // Button label
   css: '', // Additional classes for button
   type: 'button' // Button type, e.g. 'submit' or 'button'
}
```

# Validation

Read more on field validation [here](https://github.com/xtremespb/zoiaFormBuilder/wiki/Field-Validation).