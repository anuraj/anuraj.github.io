---
layout: post
title: "Quickstart: Using Agent Skills in C# with Microsoft Agent Framework"
subtitle: "In this blog post, we will learn how to expose Agent Skills (SKILL.md) directly from a C# MCP server using the ModelContextProtocol.Extensions.Skills package."
date: 2026-12-30 00:00:00
categories: [dotnet, ai, csharp]
tags: [dotnet, ai, csharp]
author: "Anuraj"
---

In this blog post, we will learn how to add modular Agent Skills to your C# AI agents using Microsoft Agent Framework and `AgentSkillsProvider` without bloating your system prompts.

Building capable AI agents in .NET often leads to a common problem: massive system prompts. As you add more domain rules, formatting templates, and workflow instructions, your prompt grows huge, token costs spike, and the model starts missing instructions.

Agent Skills solve this using progressive disclosure:

1. Advertise: The agent only sees a short list of skill names and descriptions upfront.
2. Load: When a user's request matches a skill, the agent dynamically calls load_skill to pull the full instructions into context.
3. Read & Execute: If needed, the agent can read extra reference documents or run bundled scripts on demand.

Let's build a quick console app in C# to see how this works.

### Step 1: Create the Project and Install Packages

Create a new console application and install the required Microsoft Agent Framework packages:

```bash
dotnet new console -n AgentSkillsDemo

cd AgentSkillsDemo

dotnet add package Microsoft.Agents.AI.OpenAI --prerelease
dotnet add package Azure.AI.OpenAI
```
(Note: Package names and versions may vary slightly depending on the latest preview release of the Microsoft Agent Framework.)

### Step 2: Create an Agent Skill

A file-based skill is simply a folder containing a SKILL.md file with YAML frontmatter. Create a skills/meeting-summarizer directory in your project root:

```ascii
AgentSkillsDemo/
├── Program.cs
└── skills/
    └── meeting-summarizer/
        └── SKILL.md
```

Add the following content to `skills/meeting-summarizer/SKILL.md`. Make sure the description is clear - this is what the LLM reads to decide whether to activate the skill:

```markdown
---
name: meeting-summarizer
description: Summarizes raw meeting transcripts into structured decisions and action items.
---
# Instructions

When the user asks to summarize meeting notes or transcripts:
1. Identify the top 3 key decisions made.
2. Extract all action items formatted as: `- [Owner] Task (Due Date)`.
3. Keep the summary concise and under 150 words.

```
Update your .csproj file so the skills folder gets copied to your output directory when you build:

```xml
<ItemGroup>
  <None Update="skills\**\*">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

### Step 3: Wire Up AgentSkillsProvider in C#

Now open Program.cs. We will initialize an `AgentSkillsProvider` pointing to our local skills folder and attach it to our `ChatClientAgentOptions` via `AIContextProviders`:

```csharp
using Azure.AI.OpenAI;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using System.ClientModel;

var endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")!;
var apiKey = Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY")!;
var deploymentName = "gpt-5.4-nano";

// 1. Create the underlying chat client
IChatClient chatClient = new AzureOpenAIClient(new Uri(endpoint), new ApiKeyCredential(apiKey))
    .GetChatClient(deploymentName)
    .AsIChatClient();

// 2. Configure the AgentSkillsProvider
var skillsPath = Path.Combine(AppContext.BaseDirectory, "skills");
var skillsProvider = new AgentSkillsProvider(skillsPath);

// 3. Attach the provider to the agent options
var agentOptions = new ChatClientAgentOptions
{
    Name = "WorkspaceAssistant",
    Instructions = "You are a helpful workplace assistant. Use your available skills when relevant.",
    AIContextProviders = [skillsProvider]
};

AIAgent agent = chatClient.AsAIAgent(agentOptions);

// 4. Test the agent with a matching prompt
var transcript = """
    Alex: We need to finalize the Q3 release date. Let's lock in October 15th.
    Priya: Agreed. I will update the release roadmap by Friday.
    Sam: I'll send the updated schedule to the QA team tomorrow.
    """;

var response = await agent.RunAsync($"Can you summarize these meeting notes?\n\n{transcript}");
Console.WriteLine(response);

```

### Running the Application

Run the project with `dotnet run`. Under the hood, the agent sees the meeting-summarizer description, invokes the built-in skill loader tool to read `SKILL.md`, and formats the output strictly according to your Markdown instructions - without those instructions ever cluttering your base system prompt.


### Going Further

Local folders are just one way to load skills in Microsoft Agent Framework:

* Inline & Class Skills: Use AgentInlineSkill or subclass AgentClassSkill to define skills directly in C# code.
* Remote MCP Skills: Connect to a centralized Model Context Protocol server using `UseMcpSkills`

Happy Programming.