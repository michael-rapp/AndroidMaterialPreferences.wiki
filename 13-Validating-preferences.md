Some preferences, such as the `EditTextPreference`, can be validated and therefore are extended from the class `AbstractValidateableDialogPreference`. The validation is performed according to so called validators, which can be added to the preference by using the following methods. If the validation fails, an error message will be prompted and the preference's dialog will refuse to be closed in order to ensure, that no invalid values can be stored.

```
addValidator(Validator):void
addAllValidators(Collection<Validator>):void
addAllValidators(Validator[]):void
```

Additionally, the following methods, which can be used to remove a previously added validator from the preference afterwards, are provided:

```
removeValidator(Validator):void
removeAllValidators(Collection<Validator>):void
removeAllValidators(Validator[]):void
removeAllValidators():void
```

As the library ["AndroidMaterialValidation"](https://github.com/michael-rapp/AndroidMaterialValidation) is used for the validation, please refer to the documentation of this library for further information about how the validation works.

Furthermore, preferences, which are extended from the class `AbstractValidateableDialogPreference` provide a few additional getter and setter methods that can be used to customize the validation. These properties can also be specified by using XML attributes and will be discussed in the following sections.