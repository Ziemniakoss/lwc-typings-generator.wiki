Helper types are types that normally doesn't exist but they can enhance JavaScript autocomplete.

# Salesforce namespaces

Salesforce namespace contains helper types related to Salesforce instance properties, like one that represents Tab API names.

## TabApiName

Type containing all existing tab's API names.

```js
/** @type {Salesforce.TabApiName}*/

```

# Schema namespace

Helper types in this namespace are related to SObjects and its properties.

## SObjectApiName

Type containing all API names of SObjects in org/sandbox.
Can be used on "objectApiName" property, like this:

```js
/** @type {schema.SObjectApiName} */
@api objectApiName
```

## SObjectsMap

Map in with:
- keys representing SObjects API names
- values representing [SObject interface](https://github.com/Ziemniakoss/lwc-typings-generator/wiki/Using-typings-for-SObject#usage)