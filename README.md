# AI-Powered Remote Desktop Automation using OpenCode, MCP & DeskVNC

## Project Overview

This project demonstrates AI-powered remote desktop automation using **OpenCode, OpenRouter, Model Context Protocol (MCP), and DeskVNC**.

The main objective is to control an approved remote Windows computer using simple natural-language instructions instead of manually performing every action.

An existing AI agent in OpenCode understands the user's instruction, identifies the required DeskVNC MCP tools, and uses them to interact with the remote computer.

For example, a user can enter:

> Open Notepad on the remote computer and type Hello.

The AI agent interprets the instruction and uses DeskVNC tools to perform the task on the remote desktop.

## Objectives

- Explore the practical use of Model Context Protocol (MCP).
- Connect OpenCode with DeskVNC through MCP.
- Use an existing AI agent to understand natural-language instructions.
- Enable AI-directed remote desktop interactions.
- Automate basic desktop activities through keyboard and mouse actions.
- Understand how AI models can interact with external tools.

## Technologies Used

| Technology | Purpose |
|---|---|
| OpenCode | AI agent interface for interpreting instructions and selecting tools |
| OpenRouter | Provides access to AI models |
| Model Context Protocol (MCP) | Connects OpenCode with DeskVNC tools |
| DeskVNC | Provides remote desktop access and interaction |
| Windows 11 | Local and remote operating system |

## System Architecture

```text
        User Instruction
               |
               v
        OpenCode AI Agent
               |
               v
          OpenRouter
          (AI Model)
               |
               v
              MCP
               |
               v
        DeskVNC MCP Server
               |
               v
       Remote Windows Computer
               |
               v
       Keyboard / Mouse Actions
               |
               v
         Task Completed
```

## How It Works

1. The user establishes an approved remote support connection using DeskVNC.
2. OpenCode connects to DeskVNC through its MCP server.
3. The user provides an instruction in natural language.
4. The AI agent understands the task and determines which MCP tools are needed.
5. OpenCode invokes the appropriate DeskVNC tools.
6. DeskVNC performs the requested interactions on the remote computer.
7. The AI agent checks the result using screen observations.
8. After the task, the control lease is released.

## Project Implementation

### 1. OpenCode Setup

OpenCode was installed and configured as the AI agent interface.

An AI model was configured through OpenRouter so that OpenCode could interpret user instructions and determine the appropriate actions.

### 2. OpenRouter Integration

OpenRouter was used as the model provider.

It allows OpenCode to access supported AI models through an API.

**Important:** API keys must be stored securely and must never be uploaded to GitHub.

### 3. DeskVNC MCP Integration

DeskVNC was connected to OpenCode as a local MCP server.

The MCP connection exposes remote desktop capabilities to the AI agent through available tools.

The connection was checked using:

```bash
opencode mcp list
```

Expected connection status:

```text
✓ deskvnc connected
```

### 4. Remote Computer Connection

A remote support session was established with the other computer owner's approval.

The available DeskVNC connection was inspected, and the session was attached through the appropriate DeskVNC MCP tools.

### 5. AI-Directed Automation

A natural-language instruction was provided to OpenCode.

The existing AI agent selected and invoked the necessary DeskVNC tools to perform the requested desktop actions.

No separate AI agent or custom automation script was developed for this demonstration.

## Demonstrated Test Case

### Test: Open Notepad and Type a Message

**Instruction provided:**

```text
Open Notepad on the remote computer
and type a message.
```

**Actions performed:**

1. Inspected the remote connection.
2. Checked the control status.
3. Acquired the control lease when the session was available.
4. Opened Windows Run using the keyboard.
5. Launched Notepad.
6. Typed the requested message.
7. Captured screenshots to check the result.
8. Released the control lease.

**Message entered:**

```text
Hello! This task was performed through
OpenCode AI and DeskVNC MCP.
```

**Result:** Successfully demonstrated AI-directed remote desktop interaction.

### Additional Test

Calculator automation is planned as an additional demonstration:

- Open Windows Calculator.
- Enter `125 + 275`.
- Verify that the displayed result is `400`.

This test should be marked completed only after successful execution and verification.

## Key Features

- Natural-language-based task instructions.
- Automatic MCP tool selection by the existing AI agent.
- Remote desktop interaction through DeskVNC.
- Keyboard and mouse automation.
- Screenshot-based task verification.
- Control lease acquisition and release.
- No need to build a separate AI agent.

## Requirements

- Windows 10 or Windows 11.
- OpenCode installed.
- DeskVNC installed.
- OpenRouter API key and a supported model.
- DeskVNC MCP server configured in OpenCode.
- An available and approved remote support session.
- Internet connectivity where required by the AI model and remote support service.

## Setup and Configuration

### Step 1: Install OpenCode

Install OpenCode using its official documentation:

https://opencode.ai/docs/

### Step 2: Install DeskVNC

Install DeskVNC on the local computer and ensure that its executable is accessible.

### Step 3: Configure OpenRouter

Configure an OpenRouter provider and select a supported AI model in OpenCode.

Keep the API key private. Do not commit it to the repository.

### Step 4: Configure DeskVNC MCP

Register the DeskVNC executable as a local MCP server in the OpenCode configuration.

Example for OpenCode configurations using the `mcp.servers` structure:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "deskvnc": {
        "type": "local",
        "command": [
          "C:\\Path\\To\\dvv.exe",
          "mcp"
        ]
      }
    }
  }
}
```

Replace the executable path with the actual DeskVNC installation path. Preserve other existing configuration settings.

### Step 5: Verify MCP Connection

Run:

```bash
opencode mcp list
```

Check that DeskVNC is connected.

### Step 6: Connect to the Remote Computer

Establish a remote support session and obtain the computer owner's approval before interacting with the remote desktop.

### Step 7: Give Instructions

Open OpenCode and provide a natural-language instruction, such as:

```text
Open Notepad on the remote computer
and type Hello.
```

The AI agent can select the appropriate DeskVNC MCP tools and execute the task.

## Safety and Security

- Remote access must always be authorized by the computer owner.
- Check the connection and control status before interacting.
- Do not take control while another person is actively using the computer.
- Release the control lease after completing the task.
- Never expose API keys, credentials, or private information.
- Do not capture or share another person's private screen without permission.

## Learning Outcomes

Through this project, I explored:

- Practical implementation of Model Context Protocol.
- Integration of an AI agent with external tools.
- OpenCode and OpenRouter configuration.
- Remote desktop automation.
- Natural-language-based computer interaction.
- Screenshot-based verification.
- Responsible remote access and control management.

## Future Enhancements

- Support for more desktop applications.
- Multi-step remote desktop workflows.
- Improved error handling and recovery.
- More robust visual verification.
- Additional authorized desktop automation test cases.

## Conclusion

This project demonstrates how an existing AI agent can interact with a remote computer through MCP-connected tools.

By integrating OpenCode, OpenRouter, MCP, and DeskVNC, natural-language instructions can be translated into remote desktop actions.

The project helped me gain practical exposure to Agentic AI workflows, MCP integration, and AI-powered computer automation.

---

**Project Type:** Technical Exploration / Internship Demonstration

**Domain:** Agentic AI | MCP | Remote Desktop Automation

**Developed as part of:** Internship Technical Exploration
