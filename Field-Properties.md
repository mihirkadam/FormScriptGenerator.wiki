# setValue
Sets the data value for an attribute.
```javascript
//Type : Any

//set value to name field(String Type)
MK.FSGEntity.field.name.value = "Demo Example";

//set value to customer field(Lookup Type)
MK.FSGEntity.field.primarycontactid.value = [{ id: "B7748671-5C8C-E611-80EC-C4346BAD4674", name: "Test 1", entityType: "contact" }];
```

# getValue
Gets the data value for an attribute.
```javascript
//Type : Any
var telephoneNumber = MK.FSGEntity.field.telephone1.value;
```

# getAttributeType 
Gets the type of attribute.<br/>
This method will return one of the following string values:
- boolean
- datetime
- decimal
- double
- integer
- lookup
- memo
- money
- optionset
- string
```javascript
///Type : String
var attributeType = MK.FSGEntity.field.industrycode.attributeType;
```

# getFormat
Gets formatting options for the attribute.
<br/>
This method will return one of the following string values or null:
- date
- datetime
- duration
- email
- language
- none
- phone
- text
- textarea
- tickersymbol
- timezone
- url
```javascript
///Type : String
var format = MK.FSGEntity.field.name.format;
```

# getIsDirty
Gets a Boolean value that indicates if any fields in the form have been modified.

```javascript
//Type : Boolean
var changeFlag = MK.FSGEntity.field.telephone1.isDirty;
```

# getIsPartyList
Gets True value if the lookup attribute is a partylist, otherwise false.

```javascript
//Type : Boolean
var isPartyListType = MK.FSGEntity.field.primarycontactid.isPartyList;
```

# getMaxLength
Gets the maximum length of a string or memo attribute.
```javascript
//Type : Number
var length = MK.FSGEntity.field.name.maxLength;
```

# getName
Gets the logical name of the attribute.

```javascript
//Type : String
var logicalName = MK.FSGEntity.field.primarycontactid.name;
```

# getUserPrivilege
Indicating if the user can create, read or update data values for an attribute.

The object has three Boolean properties:
- canRead
- canUpdate
- canCreate

```javascript
//Type : Object
var privilege = MK.FSGEntity.field.telephone1.userPrivilege;
```



# getMax
Indicating the maximum allowed value for an attribute.
```javascript
//Type : Number
var maxValue = MK.FSGEntity.field.creditlimit.max;
```

# getMin
Indicating the minimum allowed value for an attribute.
```javascript
//Type : Number
var minValue = MK.FSGEntity.field.creditlimit.min;
```

# getPrecision
The number of digits allowed to the right of the decimal point.
```javascript
//Type : Number
var precision = MK.FSGEntity.field.creditlimit.precision;
```

# getRequiredLevel
Indicating whether a value for the attribute is required or recommended.<br/>
Returns one of the three possible values:
- none
- required
- recommended
```javascript
//Type : String
var requiredLevel = MK.FSGEntity.field.name.requiredLevel;
```

# setRequiredLevel
Sets whether data is required or recommended for the attribute before the record can be saved.<br/>
One of the following values
- none
- required
- recommended

```javascript
//Type : String
MK.FSGEntity.field.telephone1.requiredLevel = "required";
```

# getSubmitMode
Indicating when data from the attribute will be submitted when the record is saved.
One of the following values
- always
- never
- dirty

 ```javascript
//Type : String
var submitMode = MK.FSGEntity.field.websiteurl.submitMode;
```

# setSubmitMode
Sets whether data from the attribute will be submitted when the record is saved.<br/>
One of the following values:
1. always: The data is always sent with a save.
2. never: The data is never sent with a save. When this is used the field(s) in the form for this attribute cannot be edited.
3. dirty: Default behaviour. The data is sent with the save when it has changed

 ```javascript
//Type : String
MK.FSGEntity.field.websiteurl.submitMode = "always";
```

# getDisabled
Returns whether the control is disabled.
 ```javascript
//Type : Boolean
var isDisabled = MK.FSGEntity.field.websiteurl.disabled;
```

# setDisabled
Sets whether the control is disabled.
 ```javascript
//Type : Boolean
MK.FSGEntity.field.name.disabled = true;
```

# getLabel
Get the name assigned to the control.
 ```javascript
//Type : String
var label = MK.FSGEntity.field.websiteurl
```

# setLabel
Sets the label for the control.
 ```javascript
//Type : String
MK.FSGEntity.field.fax.label = "Alternate Number";
```

# setFocus
Sets the focus on the control.
 ```javascript
//Type : Boolean
MK.FSGEntity.field.fax.focus = true;
```

# getVisible
Returns a value that indicates whether the control is currently visible.
 ```javascript
//Type : Boolean
var isVisible = MK.FSGEntity.field.websiteurl.visible;
```

# setVisible
True if the control should be visible; otherwise, false.
 ```javascript
//Type : Boolean
MK.FSGEntity.field.websiteurl.visible = true;
```

# fireOnChange
Causes the OnChange event to occur on the attribute so that any script associated to that event can execute.
 ```javascript
//Type : Boolean
MK.FSGEntity.field.description.fireOnChange = true;
```

# addCustomView
Adds a new view for the lookup dialogue box.<br/>
Object contains parameter<br/>
- viewId <br/>
          Type: String: The string representation of a GUID for a view.
- entityName <br/>
          Type: String: The name of the entity.
- viewDisplayName<br/>
          Type: String: The name of the view.
- fetchXml<br/>
          Type: String: The fetchXml query for the view.
- layoutXml<br/>
          Type: String: The XML that defines the layout of the view.
- isDefault<br/>
          Type: Boolean: Whether the view should be the default view.

 ```javascript
//Type : Object
Pending
```