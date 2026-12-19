---
uid: Codebelt.Extensions.Asp.Versioning.ApiVersionAliasParser
example:
- *content
---
Use `ApiVersionAliasParser` when callers send short version tokens such as `1`, `1.2`, or `1.2.3` over the wire but the rest of the application works with canonical `SemanticApiVersion` instances. The static `CreateSemanticVersionAlias` factory generates the alias map for a set of semantic versions, and `Parse` resolves a request token to the canonical version while the parser falls back to `ApiVersionParser.Default` for anything outside the alias table. The example below resolves `1.2` and `2` to the registered semantic versions, while `3.0` is not an alias and stays a regular API version.

```csharp
using System;
using Asp.Versioning;
using Codebelt.Extensions.Asp.Versioning;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var stable = new SemanticApiVersion(1, 2, 0);
        var next = new SemanticApiVersion(2, 0, 0);

        IApiVersionParser parser = ApiVersionAliasParser.CreateSemanticVersionAlias([stable, next]);

        foreach (var token in new[] { "1.2", "2", "3.0" })
        {
            Console.WriteLine($"{token} -> {parser.Parse(token)}");
        }

        // 1.2 -> 1.2.0
        // 2 -> 2.0.0
        // 3.0 -> 3.0
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="4fadde0d30185ce3084a0ba3"><a href="~/run-actions/4fadde0d30185ce3084a0ba3/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/4fadde0d30185ce3084a0ba3/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
