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

# setDefaultView
set the ID value of the default lookup dialog view.
 ```javascript
//Type : String
 MK.FSGEntity.field.parentaccountid.defaultView = "D234426E-1F37-4944-9255-50E19B541C4C";
```

# setNotification
Display a message near the control to indicate that data isn’t valid.<br/>
Object contains parameter<br/>
- message<br/>
Type: String: The message to display.<br/>
- uniqueId<br/>
Type: String: The ID to use to clear just this message when using clearNotification.<br/>
 ```javascript
//Type : Object
MK.FSGEntity.field.name.notification = { message: "Enter Appropriate", uniqueId: "1"}
```

# clearNotification
Remove a message already displayed for a control.
 ```javascript
//Type : String
 MK.FSGEntity.field.name.clearNotification = "1";
```

# addPreSearch
Use this method to apply changes to lookups based on values current just as the user is about to view results for the lookup.
 ```javascript
//Type : Function
 MK.FSGEntity.field.parentaccountid.addPreSearch = ExampleFSG.filterCondition;
ExampleFSG.filterCondition this is function referance.
```

# removePreSearch
 Use this method to remove event handler functions that have previously been set for the PreSearch event.
 ```javascript
//Type : Function
MK.FSGEntity.field.parentaccountid.removePreSearch = ExampleFSG.filterCondition;
ExampleFSG.filterCondition this is function referance.
```

# removePreSearch
 Use this method to remove event handler functions that have previously been set for the PreSearch event.
 ```javascript
//Type : Function
MK.FSGEntity.field.parentaccountid.removePreSearch = ExampleFSG.filterCondition;
ExampleFSG.filterCondition this is function referance.
```

# addCustomFilter
Use to add filters to the results displayed in the lookup. Each filter will be combined with any previously added filters as an “AND” condition.<br/>
Object contains below parameter<br/>
- filter
Type: String: XML filter condition for lookup.<br/>
- entityName
Type: String: The name of the entity.<br/>
Example : "account"
 ```javascript
//Type : Object
 var filterXML = "<filter type='and'><condition attribute='customertypecode' operator='eq' value='1' /></filter>";
 MK.FSGEntity.field.parentaccountid.addCustomFilter = { filter: filterXML, entityName: "account" };
```

# getInitialValue
Returns a value that represents the value set for an OptionSet or Boolean attribute when the form opened.
 ```javascript
//Type : Number
var initialValue = MK.FSGEntity.field.preferredcontactmethodcode.initialValue
```

# getSelectedOption
Returns the option object that is selected in an optionset attribute..
 ```javascript
//Type : Object
var selectedOption = MK.FSGEntity.field.preferredcontactmethodcode.selectedOption
```

# getOptions
Returns the option object that is selected in an optionset attribute..
 ```javascript
//Type : Array
 var options = MK.FSGEntity.field.preferredcontactmethodcode.options
```

# getText
Returns a string value of the text for the currently selected option for an optionset attribute.
 ```javascript
//Type : String
var text = MK.FSGEntity.field.preferredcontactmethodcode.text
```

# getShowTime
Get whether a date control shows the time portion of the date.
 ```javascript
//Type : Boolean
var showTime = MK.FSGEntity.field.createdon.showTime
```

# setShowTime
Specify whether a date control should show the time portion of the date.
 ```javascript
//Type : Boolean
MK.FSGEntity.field.createdon.showTime = false;
```