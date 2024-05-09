# CessilCellsCeaChells.CeaChore Namespace

### RequiresEnumInsertionAttribute

This attribute is used to specify that your plugin requires a specific entry within an enum to be present (and so we will insert it).

CessilCellsCeaChells inserts entries in a sorted load order every time, so entries should be synced between clients that have the *same plugins that require insertions*, __unrelated plugins don't affect it__.

**Usage**: This attribute can be applied multiple times to an assembly.  
Due to the nature of load orders, you cannot be sure of the value of an Enum at compile time, thus the necessity to use `Enum.Parse` to get both the entry and the entry's value. Using MSBuild could cause errors in this situation, as you cannot be sure of other entries being inserted before or after your plugin.

**Parameters**:
- **targetType** (`Type`): The enum type to inject the entry onto.
- **entryName** (`string`): The name of the required entry.

**Example**:
```csharp
[assembly: RequiresEnumInsertionAttribute(typeof(MyEnum), "exampleEnum")]
```

*Inserts*
```csharp
public enum MyEnum: byte {
    ...,
    exampleEnum = ?, // Value is calculated by the highest entry value on load
};
```

*Retrieval Example:*
```csharp
Enum.Parse<MyEnum>("exampleEnum"); // Retrieves entry as MyEnum
(byte)Enum.Parse<MyEnum>("exampleEnum"); // Boxes entry to get its value
```