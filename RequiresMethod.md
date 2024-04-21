# CessilCellsCeaChells.CeaChore Namespace

### RequiresMethodAttribute

This attribute is used to specify that your plugin requires a specific method to be present (and so we will create it).

**Usage**: This attribute can be applied multiple times to an assembly.

**Parameters**:
- **targetType** (`Type`): The type to inject the method onto.
- **methodName** (`string`): The name of the required method.
- **returnType** (`Type`): The return type of the required method.
- **arguments** (`params Type[]`): An (optional) number of types representing the arguments of the required method.

**Example**:
```csharp
[assembly: RequiresMethodAttribute(typeof(Player), "ExampleMethod", typeof(void), new Type[] { typeof(int), typeof(string) })]
```
**Creates**
```csharp
public void ExampleMethod(int pInt, string pString) { }
```