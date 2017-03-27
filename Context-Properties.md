# getClientUrl
 Get the URL to connect to the organization.
```javascript
//Type : String
var url = MK.FSGEntity.context.clientUrl;
```

# getUserId
Get the unique identifier for the current user.
```javascript
//Type : String
var id = MK.FSGEntity.context.userId;
```

# getUserName
Get the name of the current user.
```javascript
//Type : String
var id = MK.FSGEntity.context.userId;
```

# getUserLcid
Get the language code that represents the user’s preferred user interface language.
```javascript
//Type : Number
var id = MK.FSGEntity.context.userId;
```

# getUserRoles
Get an array of strings that represents the GUID values for each security role assigned to the current user and any teams that the user is associated with.
```javascript
//Type : Array
var userRoles = MK.FSGEntity.context.userRoles;
```

# getClient
Determine whether the script is running in the Microsoft Dynamics CRM for Outlook client.
```javascript
//Type : String
var client = MK.FSGEntity.context.client;
```

# getClientState
Determine whether the user is working offline with the Microsoft Dynamics CRM for Microsoft Office Outlook with offline Access client.
```javascript
//Type : String
var clientState = MK.FSGEntity.context.clientState;
```

# getFormFactor
Use this method to get information about the kind of device the user is using.
```javascript
//Type : Number
var formFactor = MK.FSGEntity.context.formFactor;
```

# getIsAutoSaveEnabled
Determine whether Auto save is enabled for the organization.
```javascript
//Type : Boolean
var isAutosavedEnabled = MK.FSGEntity.context.isAutoSaveEnabled;
```

# getOrgLcid
Returns the LCID value that represents the base language for the organization.
```javascript
//Type : Number
var orgLcid = MK.FSGEntity.context.orgLcid;
```

# getOrgUniqueName
Returns the unique text value of the organization’s name.
```javascript
//Type : String
var orgUniqueName = MK.FSGEntity.context.orgUniqueName;
```

# getQueryStringParameters
Returns a dictionary object of key value pairs that represent the query string arguments that were passed to the page.
```javascript
//Type : Object
var queryStrings = MK.FSGEntity.context.queryStringParameters;
```

# getTimeZoneOffsetMinutes
Returns the difference between the local time and Coordinated Universal Time (UTC).
```javascript
//Type : Object
var timeZoneOffset = MK.FSGEntity.context.timeZoneOffsetMinutes;
```