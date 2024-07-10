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

## Dealing with Collections and Maps
Persist allows saving Collections and Maps recursively, meaning that you could have an extremely complicated map structure and still be able to save such a structure. There is one problem though: Generics. In Java, generics do not persist into run time, devs have solved this problem with dark magic, reading class bytecode to figure out the generics of certain objects. This tends to be less efficient codewise and as such, Persist has chosen a different way of identifying generics: the @Typing annotation.

Failing to annotate collection and map fields with @Typing will result in an error. @Typing is Forced!

@Typing is very simple, it takes a single Class array that represents the order of the generics. Here is an example from tester code.
```java
public class TestObject2 {

    @Save
    @Typing({Integer.class,String.class})
    public Map<Integer,String> map = new HashMap<>();

    {
        map.put(1,"1");
        map.put(2,"2");
        map.put(3,"3");
        map.put(4,"4");
    }

    @Save
    @Typing({Integer.class,HashMap.class,String.class,Character.class})
    public static Map<Integer,HashMap<String,Character>> nestedMap = new HashMap<>();
    {
        HashMap<String,Character> nested1 = new HashMap<>();
        nested1.put("hi",'h');
        nested1.put("bye",'b');
        nested1.put("yo",'y');
    }
}

public class TestObject3 {
    @Save
    @Typing(String.class)
    public List<String> list = new ArrayList<>();

    {
        String s ="abcdefghijklmnopqrstuvwxy&z";
        for (int i = 0; i < s.length(); i++) {
            list.add(s.charAt(i) + "");
        }
    }

    @Save
    @Typing({ArrayList.class,String.class})
    public static List<ArrayList<String>> nestedList = new ArrayList<>();

    static {
        for (int i = 0; i < 10; i++) {
            nestedList.add(new ArrayList<>());
            ArrayList<String> a = nestedList.get(i);
            for (int j = 0; j < i; j++) {
                a.add(j + "");
            }
        }
    }
}
```