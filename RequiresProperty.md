# CessilCellsCeaChells.CeaChore Namespace

### RequiresPropertyAttribute

This attribute is used to specify that your plugin requires a specific property to be present (and so we will create it).

**Usage**: This attribute can be applied multiple times to an assembly.

**Parameters**:
- **targetType** (`Type`): The type to inject the property onto.
- **propertyName** (`string`): The name of the required property.
- **propertyType** (`Type`): The type of the required property.

**Example**:
```csharp
[assembly: RequiresPropertyAttribute(typeof(Player), "ExampleProperty", typeof(string))]
```
**Creates**
```csharp
public string ExampleProperty { get; set; };
```