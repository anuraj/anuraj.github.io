---
layout: post
title: "Quickstart: Package a C# MCP Server into an MCPB Bundle using the CLI"
subtitle: "In this blog post, we will learn how to compile a self-contained C# MCP server and pack it into a single, distributable .mcpb bundle using the mcpb.cli .NET global tool."
date: 2026-12-24 00:00:00
categories: [dotnet, mcp, csharp]
tags: [dotnet, mcp, csharp]
author: "Anuraj"
---

In this blog post, we will learn how to package a C# Model Context Protocol (MCP) server into a single .mcpb bundle using the command line.

Building an MCP server in C# is straightforward, but distributing it often creates friction. Asking users to clone a repository, install the matching .NET SDK, and manually edit local JSON configuration files is tedious and error-prone. MCP Bundles (.mcpb) solve this problem by packaging your compiled server and its manifest into a single, self-contained archive that compatible hosts can install in one click.

Let's see how we can automate this entire workflow from the CLI using the mcpb.cli .NET global tool.

### Installing the MCPB CLI Tool

First, we need to install the mcpb.cli .NET global tool, which handles manifest initialization and bundle validation. Run the following command in your terminal:

```bash
dotnet tool install -g mcpb.cli
```

### Publishing a Self-Contained Binary

Since end users might not have the exact .NET runtime installed on their machines, we should publish our C# MCP server as a self-contained executable. Let's publish the project into a dedicated `./bundle/server` staging folder:

```bash
dotnet publish -c Release -r win-x64 --self-contained true -o ./bundle/server
```

(Note: You can swap win-x64 for osx-arm64 or linux-x64 depending on the target operating system).


### Initializing and Configuring manifest.json

Next, navigate into the bundle folder and generate the manifest.json file using the CLI:

```bash
cd bundle
mcpb init
```

Open the generated manifest.json file and update the server block so the MCP host knows how to launch our compiled C# executable. We can use the `${__dirname}` variable to reference paths relative to the unpacked bundle root:

```json
{
  "manifest_version": "0.1",
  "name": "my-csharp-mcp-server",
  "version": "1.0.0",
  "description": "Custom C# MCP server",
  "server": {
    "type": "binary",
    "entry_point": "server/YourAppName.exe",
    "mcp_config": {
      "command": "${__dirname}/server/YourAppName.exe",
      "args": []
    }
  }
}

```

If you are targeting Windows On-Device Agent Registry (ODR), remember to also include the `_meta.com.microsoft.windows` section with static responses for initialize and `tools/list`.

### Packing the .mcpb File

Finally, run the pack command from inside the bundle directory to validate the manifest and generate the final archive:

```bash
mcpb pack
```

This outputs a single my-csharp-mcp-server.mcpb file ready to share and install in supported MCP hosts like Claude Desktop or Windows MCP.

Happy Programming.