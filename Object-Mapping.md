# Object Mapping
Object Mapping is the process of converting a Java Object into a Map. Persist provides a simple way to automate this process using annotations.

# Indicating what Fields should be saved.
Persist does not know what fields should be included in the map without the programmer specifying using the [@Save](https://github.com/Drathonix/Persist/blob/main/src/main/java/com/vicious/persist/annotations/Save.java) annotation. Below is an overview of its functionality.
| Option      | Description                                                                                                    |
|-------------|----------------------------------------------------------------------------------------------------------------|
| value       | Sets the name of the key of the value when in a map. Uses the AnnotatedElements's name by default              |
| description | Sets the description of the value. Used by file formats that support comments.                                 |
| raw         | When true Objects containing @Save annotations will not be converted into a map and instead use the raw value. |