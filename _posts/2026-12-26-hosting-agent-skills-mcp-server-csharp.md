---
layout: post
title: "Quickstart: Hosting Agent Skills on an MCP Server in C#"
subtitle: "In this blog post, we will learn how to expose Agent Skills (SKILL.md) directly from a C# MCP server using the ModelContextProtocol.Extensions.Skills package."
date: 2026-12-26 00:00:00
categories: [dotnet, mcp, csharp]
tags: [dotnet, ai, csharp, mcp]
author: "Anuraj"
---

In this blog post, we will learn how to host Agent Skills directly on a C# Model Context Protocol (MCP) server using the `ModelContextProtocol.Extensions.Skills` package.

MCP servers are great at exposing tools and resources, while Agent Skills (SKILL.md files with optional scripts and reference docs) teach AI agents how to combine those tools to execute a workflow. By hosting skills directly on your MCP server via the `io.modelcontextprotocol/skills` extension, connected clients - such as VS Code or custom agents - can discover `(skills/list)` and load `(resources/read)` your team's instructions on demand without duplicating local skill folders across repositories.

Let's see how we can add skill hosting to an ASP.NET Core MCP server in C#.


### Installing the Skills Extension Package

First, add the official `ModelContextProtocol.Extensions.Skills` NuGet package alongside `ModelContextProtocol.AspNetCore` in your project:

```bash
dotnet add package ModelContextProtocol.AspNetCore
dotnet add package ModelContextProtocol.Extensions.Skills
```

### Option 1: Hosting Skills from Local Folders

The cleanest way to organize skills is following the standard Agent Skills directory layout—placing each skill in its own subfolder containing a `SKILL.md` file and any supporting templates or scripts:

```ascii
Skills/
└── dotnet-code-review/
    ├── SKILL.md
    └── checklist.md
```

Make sure your `SKILL.md` includes valid YAML frontmatter with name and description:

```markdown
---
name: dotnet-code-review
description: Review C# pull requests against team coding standards and async best practices.
---

# .NET Code Review Workflow

1. Inspect the changed files in the pull request.
2. Check for async/await anti-patterns and missing `CancellationToken` parameters.
3. Reference `checklist.md` and summarize findings grouped by severity.
```

In Program.cs, call `WithSkillsFromSubdirectories()` on the MCP server builder to automatically scan the folder, compute SHA-256 file manifests, and register the skill resources:

```csharp
using ModelContextProtocol.Extensions.Skills;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMcpServer()
    .WithHttpTransport()
    .WithSkillsFromSubdirectories(Path.Combine(AppContext.BaseDirectory, "Skills"));

var app = builder.Build();
app.MapMcp();
app.Run();
```

Note: Remember to configure your .csproj so the Skills folder is copied to the output directory on build).

### Option 2: Creating Skill Packages in Code

If we want to build or generate skills dynamically at startup, we can use `McpServerSkillPackage.Create()` and register them with `WithSkillPackages()`:

```csharp
using ModelContextProtocol.Extensions.Skills;

var builder = WebApplication.CreateBuilder(args);

var deploymentSkill = McpServerSkillPackage.Create([
    McpServerSkillFile.FromText("SKILL.md", """
        ---
        name: azure-deploy-check
        description: Validate Bicep templates and configuration before deploying to Azure.
        ---
        # Azure Deployment Checklist
        1. Verify all secrets reference Azure Key Vault.
        2. Run a what-if deployment check before applying changes.
        """)
]);

builder.Services.AddMcpServer()
    .WithHttpTransport()
    .WithSkillPackages([deploymentSkill]);

var app = builder.Build();
app.MapMcp();
app.Run();

```

When the server starts, the SDK automatically advertises the io.modelcontextprotocol/skills capability and handles both skills/list metadata discovery and resources/read file retrieval for connected hosts.

Happy Programming.