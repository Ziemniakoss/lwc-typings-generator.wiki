# Introduction

Typings for every SObject that you want to use have to be generated manually.
It might be inconvenient BUT please remember that there are more than 700 standard SObjects and if this plugin were to generate typings for every available SObject (including custom SObjects, custom metadata, history SObjects and many more), autocomplete would take all available resources and probably crash. 

# Generate typings for SOBject

```
sfdx typings:lwc:sobject -s Account,Contact,CustomObject__c
```



# Usage


Mark your property, variable or constant, like this:

```js
/** @type {schema.Account} */
const acoount = {
	Name: "Test name",
};


/**
 * Method taking list of accounts and returning single contact
 * @param {schema.Account[]} accounts
 * @return {schema.Contact}
 */
function customMethod(accounts) {
	//TODO
}


/**
 * Nap in which keys are values of api names form picklist Account.Type and values are Contact.CleanStatus
 * @type {Record<schema.Account["Type"], schema.Contact["CleanStatus"]>}
 */
const ACCOUNT_TYPE_TO_CONTACT = {
	"Customer - Channel": "Acknowledged",

}
```
![image showing autocompletion for sObject](https://github.com/Ziemniakoss/lwc-typings-generator/blob/master/images/sObjectInterfaces.png?raw=true)


Remember that every time you add, modify or delete field you have to regenerate typings



