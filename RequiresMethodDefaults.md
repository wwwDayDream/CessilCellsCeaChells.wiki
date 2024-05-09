# CessilCellsCeaChells.CeaChore Namespace

### RequiresMethodDefaultsAttribute

This attribute is used to specify that your plugin requires a specific method to be present (and so we will create it) and additionally default options for the parameters supplied. This should only be used if you plan to allow optional parameters.

**Usage**: This attribute can be applied multiple times to an assembly. Normal optional argument rules apply (types must match and all optionals must occur after all required parameters.)

**Parameters**:
- **targetType** (`Type`): The type to inject the method onto.
- **methodName** (`string`): The name of the required method.
- **returnType** (`Type`): The return type of the required method.
- **argumentTypes** (`Type[]`): A required list of types representing the arguments of the required method.
- **argumentDefaults** (`object[]`): A required list of object instances representing the arguments defaults.

**Example**:
```csharp
[assembly: RequiresMethodDefaults(typeof(Player), "ExampleMethod", typeof(void), new Type[] { typeof(int), typeof(string) }, new object[] { "Default string but no default int!" })]
```
*Creates*
```csharp
public void ExampleMethod(int pInt, string pString = "Default string but no default int!") { }
```