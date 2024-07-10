# Object Mapping
Object Mapping is the process of converting a Java Object into a Map. Persist provides a simple way to automate this process using annotations.

# Indicating what Fields should be saved.
Persist does not know what fields should be included in the map without the programmer specifying using the [@Save](https://github.com/Drathonix/Persist/blob/main/src/main/java/com/vicious/persist/annotations/Save.java) annotation.