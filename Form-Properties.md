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

# clearFormNotification
Use this method to remove form level notifications.
```javascript
//Type : String
MK.FSGEntity.form.clearFormNotification = "1";
```

# setFormNotification
Use this method to display form level notifications. You can display any number of notifications and they will be displayed until they are removed using clearFormNotification.
```javascript
//Type : Object
MK.FSGEntity.form.setFormNotification = { message: "test", uniqueId: "1", level: "ERROR" }
```

# getViewPortHeight
The ViewPort is the area of the page containing form data. It corresponds to the body of the form and does not include the navigation, header, footer or form assistant areas of the page. Use the getViewPortHeight method to get the current height of the ViewPort.
```javascript
//Type : Number
var height = MK.FSGEntity.form.viewPortHeight;
```

# getViewPortWidth
The ViewPort is the area of the page containing form data. It corresponds to the body of the form and does not include the navigation, header, footer or form assistant areas of the page. Use the getViewPortWidth method to get the current width of the ViewPort.
```javascript
//Type : Number
var width = MK.FSGEntity.form.viewPortWidth;
```

# refreshRibbon
Method to cause the ribbon to re-evaluate data that controls what is displayed in it.
```javascript
//Type : Boolean
MK.FSGEntity.form.refreshRibbon = true;
```

# getCurrentControl
Method to get the control object that currently has focus on the form.
```javascript
//Type : Object
var control = MK.FSGEntity.form.currentControl;
```