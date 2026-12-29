

# LAB 01 — Understanding Tool Use Fundamentals

**Module:** 04 – Tool Use  
**Level:** Beginner  
**Language:** Python  
**API:** Claude Messages API  
**Project:** Sortly  
**Estimated duration:** 60–90 minutes

## 1. Learning objectives

By the end of this lab, you should be able to:

1. Explain what tool use means in Claude.
2. Understand why an LLM needs external tools.
3. Explain the difference between Claude requesting a tool and your application executing it.
4. Understand the tool definition and JSON schema.
5. Identify the `tool_use` response block.
6. Execute a Python function based on Claude's tool request.
7. Return the result using a `tool_result` block.
8. Understand the complete tool-use lifecycle.

## 2. Prerequisites

Before starting:

- Python 3.10+
- Basic Python knowledge
- Understanding of functions and dictionaries
- Familiarity with JSON
- Anthropic API key
- Basic understanding of Claude Messages API

## 3. Lab scenario

Imagine Asha has a folder containing several documents.

She wants Claude to help her find information about those documents.

For example:

> Find all files in my workspace.

Claude understands the request, but it cannot directly inspect your local computer.

We will give Claude access to a Python function called `list_files`.

This function will allow our application to retrieve the filenames and return the results to Claude.

## 4. Hands-on exercises

### Step 1 — Understand the tool-use architecture

Learn the responsibilities of:

- User
- Claude
- Tool definition
- Python application
- Python function
- Tool result

Understand that Claude decides whether to request a tool, but your application executes the function.

### Step 2 — Create your first Python tool

Create a Python function named `list_files`.

Its responsibility is to retrieve the filenames from the Sortly workspace.

Understand:
- Function name
- Function description
- Function parameters
- Function return value

### Step 3 — Define the tool schema

Create a JSON schema describing the `list_files` tool.

Learn the purpose of:

- `name`
- `description`
- `input_schema`
- `type`
- `properties`
- `required`

Understand why Claude needs a schema before it can request a tool.

### Step 4 — Send the tool definition to Claude

Use the Messages API to send:

- A user request
- The tool definition

Observe how Claude responds when it decides to use the tool.

### Step 5 — Understand the `tool_use` response

Inspect Claude's response.

Identify:

- `stop_reason`
- `tool_use` content block
- Tool name
- Tool input
- Tool-use ID

Understand why a tool request is not the same as tool execution.

### Step 6 — Execute the requested Python function

Build the application-side execution logic.

Your application should:

1. Identify the requested tool.
2. Read the input arguments.
3. Call the corresponding Python function.
4. Capture the function output.

### Step 7 — Return the tool result

Send the execution result back to Claude.

Understand:

- `tool_result`
- `tool_use_id`
- Conversation message sequence

Observe how Claude uses the returned information to generate its final response.

### Step 8 — Understand the complete lifecycle

Review the complete sequence:

1. User sends a request.
2. Application sends the request and tool definition to Claude.
3. Claude requests a tool.
4. Application executes the requested function.
5. Application returns the tool result.
6. Claude generates the final response.

## 5. Practical challenges

**Challenge 1:** Create a tool to count files in the workspace.

**Challenge 2:** Create a tool to retrieve the first few lines of a text file.

**Challenge 3:** Handle an invalid filename and return a meaningful error.

## 6. Knowledge check

Answer these questions:

1. Can Claude directly execute a Python function defined on your computer?
2. What is the purpose of `input_schema`?
3. What does `stop_reason = "tool_use"` indicate?
4. Who executes the requested Python function?
5. Why must `tool_result` contain the matching `tool_use_id`?
6. What happens after Claude receives the tool result?

## 7. Expected outcome

At the end of this lab, you should have a working Python application where Claude can request a tool, your application executes it, and Claude uses the returned information to answer the user.

**Key takeaway:** Claude decides which tool to request. Your application is responsible for executing that tool and returning its result.

