Welcome to the lwc-typings-generator wiki!

# Instalation

To install as sfdx plugin (recommend way), execute command
```sh
sfdx plugins:install lwc-typings-generator
```

# Basic use

To generate typings for standard library, labels and apex classes, use
```
sfdx typings:lwc
```
Run this command every time you add apex class, lightning component or custom label.

Then, for every SObject that you intend to use on frontend, use
```
sfdx typings:lwc:sobject -s Account,YourSobject,RemeberToSeparateThemWithComa
```

Done! 



