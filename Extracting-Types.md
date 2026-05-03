
# Basics
Extracting a class or interface is as simple as adding an the `ScriptObject` attribute to the class.  From there, all properties and documentation are automatically extracted to a TypeScript file.  This output file location is configured by the `serverObjectsResultFilepath` configuration option.

As a example, the following C# object:

```C#

/// <summary>
/// This is my class
/// </summary>
[ScriptObject]
public class MyClass
{
  /// <summary>
  /// Gets the first property
  /// </summary>
  public string PropertyOne { get; }
  
  public int PropertyTwo { get; }
  
  public List<string> PropertyThree { get; }
}
```

will be extracted to the following TypeScript object

```TypeScript
/*
 * This is my class
 */
export interface MyClass {
  /** Gets the first property */
  PropertyOne: string;
  
  PropertyTwo: number;
  
  PropertyThree: string[];
}
```

Starting in `v4.0.0`, C# types annotated with nullable info will be appropriately marked "nullable" in TypeScript

```C#

/// <summary>
/// This is my class
/// </summary>
[ScriptObject]
public class MyClass
{
  /// <summary>
  /// Gets the first property
  /// </summary>
  public string? PropertyOne { get; }
  
  public int? PropertyTwo { get; }
  
  public List<string>? PropertyThree { get; }
}
```

will be extracted to the following TypeScript object

```TypeScript
/*
 * This is my class
 */
export interface MyClass {
  /** Gets the first property */
  PropertyOne: string | null;
  
  PropertyTwo: number | null;
  
  PropertyThree: string[] | null;
}
```

The other alternative for classes is to use `ScriptObjectsAttribute`.  For this assembly level attribute, you can specify types that are in another project or DLL.  You might use this if you don't want to install the nuget package in your core project or referenced code from another DLL.  Here is how you might use it:

```C#
[assembly: ScriptObjects(typeof(Class1), typeof(Class2), ...)]
[assembly: ScriptObjects("./Scripts/NonDefaultLocation.ts", typeof(Class3), typeof(Class3), ...)]
```

As demonstrated above, you can optionally group objects and save them to a different typescript file by specifying a relative path from the project root as the first parameter of the attribute.  The above settings will add `Class1` and `Class2` to the default output and `Class3` and `Class4` to the "NonDefaultLocation.ts" file.

Enums are extracted by adding the `ScriptEnum` attribute.  This will create an enumeration type in TypeScript.  As another example:

```C#
[ScriptEnum]
public enum MyEnum 
{
  One = 1
  Two = 2,
  ThreeHundred = 300
}

```

will give you 

```TypeScript
export enum MyEnum {
  One = 1,
  Two = 2,
  ThreeHundred = 300
}
```

The `ScriptEnum` attribute has one property named `UseExtendedSyntax` that can be used to export the enum with some additional properties that are sometimes useful if your enum might have a display name or abbreviation.  Note, to add a display name or abbreviation, you can use any attribute that inherits from `IEnumDisplayNameProvider`.  A default implementation is provided in `EnumDisplayName`.  Due to the nature of parsing the code, **it is important that all properties be defined in the constructor as Named Arguments**.

```C#
[ScriptEnum(UseExtendedSyntax = true)]
public enum MyEnum 
{
  One = 1
  Two = 2,
  [DefaultEnumDisplayNameProvider(DisplayName = "Three Hundred", Abbreviation = "3 Hundo")]
  ThreeHundred = 300
}

```

will give you 

```TypeScript
export let MyEnum = {
  One = {
    id: 1,
    name: "One",
    abbrev: "One"
  },
  Two = {
    id: 2,
    name: "Two",
    abbrev: "Two"
  },
  ThreeHundred = {
    id: 300,
    name: "Three Hundred",
    abbrev: "3 Hundo"
  }
}
```

# Property Name Casing
(Available in v1.2.0)

By default, the casing of property names is not changed.  Using the `nameCasingConverter` configuration setting, you can change that to use camel casing.

Also, note that `System.Text.Json.Serialization.JsonPropertyName` and `Newtonsoft.Json.Serialization.JsonProperty` will always be respected.

Example:
```csharp
public class MyType
{
    // System.Text.Json
    [JsonPropertyName("overrideOne")]
    public int PropOne {get; set; }

    // Newtonsoft.Json
    [JsonProperty(PropertyName = "overrideTwo")]
    public string PropTwo {get; set; }

}
```

Generates:
```typescript
export interface MyType {
   overrideOne: number;

   overrideTwo: string;
}
```
