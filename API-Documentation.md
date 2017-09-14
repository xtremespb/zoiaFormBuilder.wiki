There are several methods you can use in zoiaFormBuilder to interact with your form.

To call a method, the following syntax can be used for example:

```javascript
$('#form1').zoiaFormBuilder().loadData({ id: id });
```

### setValidation(flag)

`flag` can be set either to `true` or `false`.
If `true`, the validation process will be started each time the form is submitting (no validation otherwise).

### setEditMode(flag)

`flag` can be set either to `true` or `false`.
If `true`, the form edit mode will be activated. During validation, `mandatoryEdit` values will be used (instead of `mandatoryCreate`).

### clearErrors()

Reset form errors if any. All error messages will be cleared.

### resetForm()

Clear form errors (`clearErrors()` will be called) and reset all values to its defaults.

### serialize()

Serialize form data and return the corresponding JSON.

### deserialize()

Deserialize form data and set the corresponding form values.

### loadData(data)

Load data from server and set the corresponding field values. `data` is the object which will be passed to the server as AJAX data.

### captchaRefresh() 

Refresh captcha image.

### validate(items)

Validate the form. Returns the following object:

```javascript
{ data: data, errors: errors }
```

The `data` object contains field names and the corresponding values, the `errors` object contains field errors if any.

### errors(errors)

Render all errors from `errors` object (got from `validate(items)` method). The corresponding errors will be displayed, the first field will be focused.