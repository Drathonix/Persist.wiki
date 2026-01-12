So, you want to save something to the hard disk? You've come to the right place.

Here's an example class

```java
public class Example {
    @PersistentPath
    public static final String path = "data/example.json5";
    @Save
    public static int exampleVersion = 0;
    @Save(description = "The name of this project")
    public static String projectName = "Persist";

    public static void main(String[] args){
         //First reads the file if it exists.
         PersistShortcuts.readFromFile(Example.class);
         System.out.println(projectName + ":" + exampleVersion);
         if(exampleVersion == -1){
             //This change will be saved to file if it occurs.
             exampleVersion=2;
         }
         //Overwrites/writes the file
         PersistShortcuts.saveToFile(Example.class);
    }
}
```
If you run this compile and run this code, a rawtext file will generate at data/example.json5. You can edit the raw JSON and rerun the code to see the effect of file modification.

At this point, you should now know how to save basic fields to files. Be sure to check out [Object Mapping](https://github.com/Drathonix/Persist/wiki/Object-Mapping) for advanced information regarding the @Save annotation.
