Because most people just want to simply write something to a file, Persist provides a few shortcuts for doing so.

# PersistShortcuts

### init(Object)
Init runs readFromFile(Object) and saveAsFile(Object). Requires a [@PersistentPath](https://github.com/Drathonix/Persist/wiki/PersistentPath) marked field.

### saveAsFile

This method has 3 different forms.

1. saveAsFile(Object) - Saves the object to the file name specified by the object's provided [@PersistentPath](https://github.com/Drathonix/Persist/wiki/PersistentPath) annotation using the annotation's [notation](https://github.com/Drathonix/Persist/wiki/Notations) setting.
2. saveAsFile(NotationFormat, Object, String) - Saves the object using the provided notation format to the path specified.
3. saveAsFile(NotationFormat, WrappedObjectMap, fileName) - The most specific. Saves the provided map using the notation format and the path specific.

### readFromFile

This method has 2 different forms.

1. readFromFile(Object) - Reads