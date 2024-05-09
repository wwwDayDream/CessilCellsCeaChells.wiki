# CessilCellsCeaChells.CeaChore Namespace

### RequiresPropertyAttribute

This attribute is used to specify that your plugin requires a specific property to be present (and so we will create it).

**Usage**: This attribute can be applied multiple times to an assembly.

**Parameters**:
- **targetType** (`Type`): The type to inject the property onto.
- **propertyName** (`string`): The name of the required property.
- **propertyType** (`Type`): The type of the required property.
- **singletonOnAccess** (`bool` = `false`) *(Optional)*: Whether to create boilerplate in the getter to create an instance on the underlying field if it doesn't exist (and the type has a parameterless constructor).

**Example**:
```csharp
[assembly: RequiresProperty(typeof(Player), "ExampleProperty", typeof(string))]
```
*Creates*
```csharp
public string ExampleProperty { get; set; };
```

**Example**:
```csharp
using TestNamespace;
[assembly: RequiresProperty(typeof(Player), "ExampleProperty", typeof(Test), true)]

namespace TestNamespace {
    public class Test {}
}
```
*Creates*
```csharp
// Here `this.<ExampleProperty>k__BackingField` is the name of the underlying field.
public Test ExampleProperty
{
	[CompilerGenerated]
	get
	{
		if (this.<ExampleProperty>k__BackingField == null)
		{
			this.ExampleProperty = new Test();
		}
		return this.<ExampleProperty>k__BackingField;
	}
	[CompilerGenerated]
	set
	{
		this.<ExampleProperty>k__BackingField = value;
	}
}
```