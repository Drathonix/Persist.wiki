You may end up creating classes like these:
```java
public class Example extends HashMap<String,String> {
    @Save
    public int count = 0;
}
```
This class is both Objectifiable and is a Map. Persist has to decide whether to store the Map's entries or the fields marked with @Save.

This wiki entry should hopefully clear up how it does this:

# Priority of Types

1. nulls - stored as null
2. Referenceables - stored as the reference if field is not marked with @Objectifiable or the object contains no @Save fields.
3. Objectifiables - stored as a map of field-value entries.
4. Collections
5. Maps
6. Arrays
