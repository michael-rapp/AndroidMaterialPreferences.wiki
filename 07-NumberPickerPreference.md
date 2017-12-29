The purpose of the class `NumberPickerPreference` is to provide a preference implementation, which allows to choose a decimal number by using a `NumberPicker` widget. Such a widget allows to scroll through the range of possible numbers.

## 7.1 Getter and setter methods

The library's API provides the following getter and setter methods in order to adjust the properties of a `NumberPickerPreference` programmatically. Furthermore, the methods of the base class `DialogPreference` can also be used.

## 7.2 XML attributes

Alternatively, the properties, which can be set by the using the setter methods, which have been discussed in the previous section, can be specified by using XML attributes. The following attributes are available.

| XML attribute         | Description                                                                                                                          | Format  |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------|---------|
| `android:defaultValue`  | The default number of the preference.                                                                                                | `integer` |
| `custom:useInputMethod` | Whether it should be possible to enter a number by using the keyboard, or not.                                                       | `boolean` |
| `custom:min`            | The minimum number, the preference allows to choose.                                                                                 | `integer` |
| `android:max`           | The maximum number, the preference allows to choose.                                                                                 | `integer` |
| `custom:unit`           | The unit, which is appended to the preference's current number for textual representation. If the unit is null, no unit is appended. | `string`  |
| `custom:stepSize`       | The step size the preference's current number is increased or decreased by, when the user moves the selector wheel.                  | `integer` |