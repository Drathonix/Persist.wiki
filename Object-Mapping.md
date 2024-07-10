# Object Mapping
Object Mapping is the process of converting a Java Object into a Map. Persist provides a simple way to automate this process using annotations.

# Indicating what Fields should be saved.
Persist does not know what fields should be included in the map without the programmer specifying using the [@Save](https://github.com/Drathonix/Persist/blob/main/src/main/java/com/vicious/persist/annotations/Save.java) annotation. Below is an overview of its functionality.
| Option      | Description                                                                                                    |
|-------------|----------------------------------------------------------------------------------------------------------------|
| value       | Sets the name of the key of the value when in a map. Uses the AnnotatedElements's name by default              |
| description | Sets the description of the value. Used by file formats that support comments.                                 |
| raw         | When true Objects containing @Save annotations will not be converted into a map and instead use the raw value. |

### Brief example
```java
public class Person {
    @Save(description="The person's name.")
    public String name;
    @Save("int_id")
    public int id;

    public Person(String name, int id){
        this.id=id;
        this.name=name;
    }

    public static void main(String[] args) {
        System.out.println(Mappifier.DEFAULT.mappify(new Person("Jim",0)));
    }
}
```
When Mappified the WrappedObjectMap "{name=("Jim")[The person's name.], int_id=(0)[]}" will be returned.

## What Can be Mappified?
Persist supports mapping nearly any data in any structure and will go as far as it possibly can before giving up. Unsupported objects will by default be treated as raw=true and be written to the WrappedObjectMap without being further modified. Expect unusual behavior with unsupported objects.

| Object Type           | Supported | Action                                                                |
|-----------------------|-----------|-----------------------------------------------------------------------|
| primitives            | ✅         | Stored Raw                                                            |
| boxed primitives      | ✅         | Stored Raw                                                            |
| Strings               | ✅         | Stored Raw                                                            |
| Maps                  | ✅         | Converted into WrappedObjectMaps. All values will be mappified        |
| Collections           | ✅         | Converted into WrappedObjectLists. All values will be mappified       |
| Arrays                | ❌         | Stored Raw, may cause issues with file formats.                       |
| Enums                 | ✅         | If @Save members are present, will mappify, otherwise will store raw. |
| @Save Objects         | ✅         | Mappified.                                                            |
| Classes (.class)      | ✅         | If @Save members are present, will mappify, otherwise will store raw. |
| Stringifiable Objects | ✅         | Stored Raw, serialized by file writers. Deserialized by unmappify.    |
| Everything Else       | ❌         | Stored Raw, may cause issues with file formats.                       |