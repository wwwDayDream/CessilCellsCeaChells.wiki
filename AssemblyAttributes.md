## What is an Assembly Attribute?
C# Attributes can also be applied to your assembly (what?!) and there are some specific limitations.

## Restrictions
- Assembly attributes must be outside of any namespace declarations.
- Assembly attributes must explicitly state they are applying to the assembly with a preceeding tag `assembly: ` inside the attribute brackets.

Examples can be seen below:

#### ❌ Fails - Assembly Attribute Inside Namespace
```csharp
using System;
using CessilCellsCeaChells.CeaChore;

namespace MyTestMod {
    [assembly: RequiresField(...)]
}
```

#### ✔️ Succeeds
```csharp
using System;
using CessilCellsCeaChells.CeaChore;

[assembly: RequiresField(...)]
```

Now you can add any of the following attributes:
***
- [\[assembly: RequiresField(...)\]](https://github.com/wwwDayDream/CessilCellsCeaChells/wiki/RequiresField.md)
- [\[assembly: RequiresProperty(...)\]](https://github.com/wwwDayDream/CessilCellsCeaChells/wiki/RequiresProperty.md)
- [\[assembly: RequiresMethod(...)\]](https://github.com/wwwDayDream/CessilCellsCeaChells/wiki/RequiresMethod.md)