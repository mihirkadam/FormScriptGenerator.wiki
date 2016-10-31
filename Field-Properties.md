#setValue
Sets the data value for an attribute
```javascript
//set value to name field(String Type)
MK.FSGEntity.field.name.value = "Demo Example";

//set value to customer field(Lookup Type)
MK.FSGEntity.field.primarycontactid.value = [{ id: "B7748671-5C8C-E611-80EC-C4346BAD4674", name: "Test 1", entityType: "contact" }];
```

#getValue
Gets the data value for an attribute
```javascript
//get value from telephone field(String Type)
var telephoneNumber = MK.FSGEntity.field.telephone1.value;
```

#getAttributeType 
Gets the type of attribute.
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
/// get attributeType of (Option Set Field)
var attributeType = MK.FSGEntity.field.industrycode.attributeType;
```

#getFormat
Gets formatting options for the attribute.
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
///get format
var format = MK.FSGEntity.field.name.format;
```

#getIsDirty
Gets a Boolean value that indicates if any fields in the form have been modified.
```javascript
//get isDirty
var changeFlag = MK.FSGEntity.field.telephone1.isDirty;
```

#getIsPartyList
Gets True value if the lookup attribute is a partylist, otherwise false.
```javascript
//getIsPartyList
var isPartyListType = MK.FSGEntity.field.primarycontactid.isPartyList;
```

#getMaxLength
Gets the maximum length of a string or memo attribute.
```javascript
//getMaxLength
var length = MK.FSGEntity.field.name.maxLength;
```

#getName
Gets the logical name of the attribute.
```javascript
//getName
var logicalName = MK.FSGEntity.field.primarycontactid.name;
```

#getUserPrivilege
Indicating if the user can create, read or update data values for an attribute.
The object has three Boolean properties:
- canRead
- canUpdate
- canCreate

- Type : object
```javascript
//getUserPrivilege
var privilege = MK.FSGEntity.field.telephone1.userPrivilege;
```



#getMax
Indicating the maximum allowed value for an attribute.
- Type : Number
```javascript
//getMax
var maxValue = MK.FSGEntity.field.creditlimit.max;
```




