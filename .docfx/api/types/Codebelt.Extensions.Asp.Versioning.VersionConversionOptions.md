---
uid: Codebelt.Extensions.Asp.Versioning.VersionConversionOptions
example:
- *content
---
Use `VersionConversionOptions` to control how a .NET `Version` is translated into a `SemanticApiVersion` by `SemanticApiVersion.FromVersion`. The options let callers decide whether the `Revision` component is folded into the build metadata and which identifier labels that segment. Configure them through the `Action<VersionConversionOptions>` parameter of `SemanticApiVersion.FromVersion`. The example below opts into revision mapping and renames the build-metadata key to `build`, so a four-part `Version(1, 2, 3, 4)` renders as `1.2.3+build.4`.

```csharp
using System;
using Codebelt.Extensions.Asp.Versioning;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var assemblyVersion = new Version(1, 2, 3, 4);

        var semanticVersion = SemanticApiVersion.FromVersion(assemblyVersion, (VersionConversionOptions options) =>
        {
            options.IncludeRevision = true;
            options.RevisionIdentifier = "build";
        });

        Console.WriteLine(semanticVersion); // 1.2.3+build.4
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="6f14863c0b151f17058e7e9b"><a href="~/run-actions/6f14863c0b151f17058e7e9b/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/6f14863c0b151f17058e7e9b/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
