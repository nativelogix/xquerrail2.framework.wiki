XQuerrail supports all common xml schema types and additionally adds support for Native MarkLogic Types and application enhanced type system.  The following describes all types supported for model fields.

##Native MarkLogic Types:
* `triple` - Allows the creation of a sem:triple as a child of the given element
* `point` - Supports a cts:point element as lat/long pairs.  The elements will have a child-element of latitude and longitude 

##Custom Types:
* `id` - assigns a unique reference for element based on fn:generate-id()
* `identity` -  Provides a unique key identity for each document.  Based on the configuration (_/config/config.xml) will use UUID or a id assigned by fn:generate-id()
* `create-user` - On the creation of a new document will capture the current system user.  Subsequent updates will not change this value
* `create-timestamp` - On the creation of a new document will capture the current system dateTime. Subsequent updates will not change this value
* `update-user` - On update of a document will capture the update user.  Each update will change the value of the update user
* `update-timestamp` - on update of a document will capture the current system dateTime.  Each update will change the value of the update timestamp

* `binary` allows the support to reference a binary element.  The binary will be stored external from the document and the element will hold the reference

* `reference` - Provides the ability to link to another model instance by key or keyValue.  The reference will hold the id as an attribute `@ref-id` and the element text as the `keyLabel` of the model

* `schema-element` - The schema element supports complex xml structure not covered by simple types.  It basically allows you to insert anything you want as xml.

