Many widgets in zoiaFormBuilder can be validated with a flexible validation schema. It has the following syntax:

```javascript
validation: {
    mandatoryCreate: true, // The field is mandatory in "create" mode (default)
    mandatoryEdit: true, // The field is mandatory in "edit" mode
    length: {
        min: 6, // Min. content length
        max: 129 // Max. content length
    },
    regexp: /^[A-Za-z0-9_\-]+$/, // Regular expression to validate
    process: (item) => { // Function to process the value
        return item.trim().toLowerCase();
    }
}
```

All validation items are optional.