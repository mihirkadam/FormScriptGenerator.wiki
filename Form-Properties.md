# close
Method to close the form.
```javascript
//Type : Boolean
MK.FSGEntity.form.close = true;
```

# getFormType
Method to get the form context for the record.
```javascript
//Type : Number
var formType = MK.FSGEntity.form.formType;
```

# getFormType
Method to get the form context for the record.
The following table lists the form types that correspond to the return value.
    Value        Form Type
*********************************************
    0            Undefined
    1            Create
    2            Update
    3            Read Only
    4            Disabled
    5            Quick Create (Deprecated)
    6            Bulk Edit
    11            Read Optimized (Deprecated)
*********************************************
```javascript
//Type : Number
var formType = MK.FSGEntity.form.formType;
```