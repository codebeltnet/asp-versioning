---
uid: Codebelt.Extensions.Asp.Versioning.SemanticApiVersion
example:
- *content
---
Use `SemanticApiVersion` when API-version ordering must follow Semantic Versioning while equality still distinguishes exact build identities. In this example, two builds have equal precedence, but they remain different exact API-version values. A pre-release sorts before its stable version.

```csharp
using System;
using Codebelt.Extensions.Asp.Versioning;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var buildOne = new SemanticApiVersion(1, 2, 3, buildMetadata: "build.1");
        var buildTwo = new SemanticApiVersion(1, 2, 3, buildMetadata: "build.2");
        var preview = new SemanticApiVersion(1, 2, 3, "rc.1");

        Console.WriteLine($"Same precedence: {buildOne.CompareTo(buildTwo) == 0}"); // True
        Console.WriteLine($"Same identity: {buildOne.Equals(buildTwo)}"); // False
        Console.WriteLine($"{preview} before {buildOne}: {preview.CompareTo(buildOne) < 0}"); // True
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="af32cc9478b796d2fbe9f6d5"><a href="~/run-actions/af32cc9478b796d2fbe9f6d5/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/af32cc9478b796d2fbe9f6d5/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
