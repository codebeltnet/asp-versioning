---
uid: Codebelt.Extensions.Asp.Versioning.SemanticApiVersionParser
example:
- *content
---
Use `SemanticApiVersionParser` when a raw API-version value must be parsed before it is passed into `Asp.Versioning` services. The parsed result is still an `ApiVersion`, but callers can use the semantic subtype to inspect patch, pre-release, and build metadata values. Use `TryParse` for values that come from a client, so that invalid input does not throw.

```csharp
using System;
using Codebelt.Extensions.Asp.Versioning;

namespace Examples;

public class Program
{
    public static void Main()
    {
        foreach (var requestedVersion in new[] { "1.4.2", "2.0.0-rc.1+build.7", "latest" })
        {
            Console.WriteLine($"{requestedVersion}: {Describe(requestedVersion)}");
        }

        // 1.4.2: Stable API 1.4.2
        // 2.0.0-rc.1+build.7: Preview API rc.1
        // latest: Not a semantic version
    }

    private static string Describe(string requestedVersion)
    {
        var parser = new SemanticApiVersionParser();
        if (!parser.TryParse(requestedVersion, out var apiVersion) || apiVersion is not SemanticApiVersion semanticVersion)
        {
            return "Not a semantic version";
        }

        return semanticVersion.Prerelease == null
            ? $"Stable API {semanticVersion.MajorVersion}.{semanticVersion.MinorVersion}.{semanticVersion.PatchVersion}"
            : $"Preview API {semanticVersion.Prerelease}";
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="1e01a2907d9e054bf5766068"><a href="~/run-actions/1e01a2907d9e054bf5766068/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/1e01a2907d9e054bf5766068/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
