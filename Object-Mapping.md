Object Mapping is the process of converting a Java Object into a Map. Persist provides a simple way to automate this process using annotations.

# Indicating what Fields Should be Included in a Map.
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
| Arrays                | ✅         | Converted into WrappedObjectLists. All values will be mappified       |
| Enums                 | ✅         | If @Save members are present, will mappify, otherwise will store raw. |
| @Save Objects         | ✅         | Mappified.                                                            |
| Classes (.class)      | ✅         | If @Save members are present, will mappify, otherwise will store raw. |
| Stringifiable Objects | ✅         | Stored Raw, serialized by file writers. Deserialized by unmappify.    |
| Everything Else       | ❌         | Stored Raw, may cause issues with file formats.                       |

## Dealing with Collections and Maps
Persist allows saving Collections and Maps recursively, meaning that you could have an extremely complicated map structure and still be able to save such a structure. There are only two rules: the field must not be null, and must be annotated with @Typing.

Failing to annotate collection and map fields with @Typing will result in an error, it is necessary for Persist to be able to properly encode and decode Collections and Maps. @Typing is Forced!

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

## Saving Getters and Setters
The @Save annotation can also be applied to non-abstract Methods and comes with another annotation @Save.Setter to provide support for intercepting set and get operations. This can best be explained by first presenting you a class using these features.

```java
public class TestObject5 {
    @Save
    public int int0 = 0;
    public int int1 = 1;

    @Save.Setter("int0")
    public void setInt0(int value) {
        int0 = value;
    }

    @Save("int1")
    public int getInt1(){
        return int1;
    }

    @Save.Setter("int1")
    public void setInt1(int value) {
        int1 = value;
    }
}
```
As seen, this class has 2 Savable fields: int0 and int1. int0 is annotated with @Save directly, meaning that the field with act as a 'getter'. There is also a method annotated with @Save.Setter("int0") which will act as the field's setter method. In this circumstance, the field will be read via the reflective Field object and set via the reflective Method object. In this way you could intercept set operations.

The Field int1 is not annotated with @Save, rather a getter method is annotated with @Save. In this instance, the getter method will replace the field as int1's getter.

## Extension and Field overrides
You may have a super class with @Save fields and a child class also containing @Save fields. In such a circumstance, the child will both have its parent and its own fields saved. Fields of the same name will be overshadowed by child classes.

Consider this example
```java
public class A {
    @Save
    public int i = 0;
}
public class B extends A{
    @Save
    public double i = 0.0D;
}
```
In this instance, mappifying B will only save the double Field while mappifying A will save the int field. This mechanic also applies to methods, and notably Getter methods will override Getter fields of the same name even in the same class.

## Abstraction
Consider a situation where you have an interface that requires implementing a setter and getter for a value you typically want to save.
```java
public interface Rock {
   @Save("size")
   int getSize();
   @Save.Setter("size")
   void setSize(int size);
}
```
You may think that by implementing Rock in some other class, Boulder, that these would be valid methods. Unfortunately, due to how method overriding works in java, they are not. The interface methods will be overridden by the methods in Boulder, meaning that unless the getSize and setSize methods in the child class also have the annotations, an error will occur when trying to mappify. You can solve this problem by instead using wrapper default methods.
```java
public interface Rock {
   int getSize();
   void setSize(int size);

   @Save("size")
   default int exposeSize(){
      return getSize();
   }
   @Save.Setter("size")
   default void consumeSize(int size){
      setSize(size);
   }

}
```
When this is done, any class that implements Rock will allow the size attribute to be included in mappify. The same logic also applies to abstract methods in abstract classes, you must use wrapper methods to avoid issues.

## Automation Annotations
First of all, if you are looking to change the structure of a file after it has already been created, check out [data fixing](https://github.com/Drathonix/Persist/wiki/Data-Fixing)

The following annotations merely apply simple changes when setting a value.

1. @Range: when applied to numerical savable element this will clamp the value to the minimum and maximum provided when a set operation is called by the mappifier.