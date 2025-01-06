Chances are your file format may change in the future. Persist comes fit with a few annotations to help make changes to old files without losing information in the process.

## File-Type Migration
Persist supports JSON5, JSON, and GON by default. You may have set a file as .json to begin with and want to migrate to .json5. Conveniently, this feature is already enabled in the @PersistentPath annotation with "autoMigrate".

If you ever change the file extension, Persist will look for files of other extensions (supported by persist) and will read and replace them with updated files.

## Relocating a Value (Simple)
You may find yourself in a situation like this:

```java
public class Config {
    @Save
    public int ConfigVer = 0;
}
```
When the Config class is mappified it will have one entry "ConfigVer" with a int value of 0. Perhaps you decide that you want to rename "ConfigVer" to "version". Unfortunately this will cause the previously mapped value to be lost. This is where @AltName comes into play.

@AltName can be applied to any member marked with @Save to provide a list of other names it can be referenced by. The alternate names must be valid. Alt names that are already taken by other savable elements will simply be ignored.
```java
public class Config {
    @Save
    @AltName("ConfigVer")
    public int version= 0;
}
```
This will make the version field referenceable by both "ConfigVer" and "version" without any significant performance loss.

## Relocating a Value (Advanced)
What if the value you want to relocate is in a child map or needs to be moved to a child map? Example:
```java
//Old config
public class Config {
    @Save
    public static boolean enableFeature = true;
}
```
```java
//New config
public class Config {
    @Save
    public static Feature feature = new Feature();

    public static class Feature {
        @Save
        public static boolean enabled = true;
    }
}
```
When the new config structure is loaded the current state of "enableFeature" is lost even though you may want feature/enabled to take its value. This can be achieved using @ReplaceKeys.

@ReplaceKeys is different from @AltName in a few ways.

1. It is applied to the Type declaration rather than individual savable members.
2. It is significantly more computationally expensive, it is applied on most of a map when read.
3. It uses map-path format where a value is referenced by "key1/key2/key3" where each / indicates entering a submap.
4. It adds a Reserved value to the map "T_V_" (Transformer Version)

@ReplaceKeys will only run if the Map's stored Transformer Version variable is different from in code. It uses minimally more storage space to avoid running the transformer multiple times unnecessarily.

Anyways, here's how we can make the example code work in the intended way.
```java
//New config                                                    VVV old key              VVV submap VVV new key VVV increase each change made.
@ReplaceKeys(staticReplacements = @ReplaceKeys.Pair(target = "enableFeature",replacement="feature/enabled"),transformerVersion = 1)
public class Config {
    @Save
    public static Feature feature = new Feature();

    public static class Feature {
        @Save
        public static boolean enabled = true;
    }
}
```
