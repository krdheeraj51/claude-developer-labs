

# LAB 03 — Tool Execution and Response Handling

**Module:** 04 – Tool Use  
**Level:** Intermediate  
**Language:** Python  
**API:** Claude Messages API  
**Project:** Sortly  
**Estimated duration:** 90–120 minutes

## 1. Learning objectives

By the end of this lab, you should be able to:

1. Understand how an application processes Claude's tool requests.
2. Identify tool-use blocks in Claude's response.
3. Extract tool names and input arguments.
4. Build a tool dispatcher in Python.
5. Execute the correct Python function.
6. Return results using `tool_result`.
7. Match tool results using `tool_use_id`.
8. Handle multiple tool calls.
9. Handle tool execution errors.
10. Understand how Claude continues after receiving tool results.

## 2. Prerequisites

Before starting:

- Complete Lab 1 and Lab 2.
- Understand Python functions and dictionaries.
- Understand JSON schemas.
- Understand the Claude Messages API.
- Have a working Sortly project.

## 3. Lab scenario

Asha asks Sortly:

> Find all files in my workspace and tell me which ones are related to finance.

Claude has access to the following tools:

- `list_files`
- `read_file_head`
- `move_file`
- `rename_file`

Claude decides that it needs to inspect the available files.

It sends a tool request.

But who executes the function?

Your Python application.

In this lab, we will implement that execution mechanism.

## 4. Hands-on exercises

### Step 1 — Inspect Claude's tool-use response

Send a request to Claude with the available tool definitions.

Inspect the response and identify:

- `stop_reason`
- `content`
- `type`
- `name`
- `input`
- `id`

Understand what happens when Claude requests a tool.

Example conceptual response:

```json
{
  "type": "tool_use",
  "id": "toolu_example123",
  "name": "list_files",
  "input": {}
}
```

Note: The ID above is illustrative. Claude generates the actual ID.

### Step 2 — Understand the tool-use ID

Learn why every tool-use request has a unique ID.

Understand the relationship between:

```text
tool_use.id
       |
       v
tool_result.tool_use_id
```

The result must reference the corresponding tool-use request.

### Step 3 — Create a tool dispatcher

Create:

```text
core/
└── tool_executor.py
```

The dispatcher's responsibility is to:

1. Receive a tool name.
2. Receive the tool arguments.
3. Identify the matching Python function.
4. Execute the function.
5. Return the result.

Create a mapping between tool names and their Python functions.

Conceptual example:

```python
TOOL_MAP = {
    "list_files": list_files,
    "read_file_head": read_file_head
}
```

Understand why a mapping is better than writing many unrelated conditional statements.

### Step 4 — Execute the first tool request

Create:

```text
demos/
└── p3_execute_tool.py
```

Implement the following flow:

1. Send a user message to Claude.
2. Provide the tool definitions.
3. Receive Claude's response.
4. Find the `tool_use` block.
5. Extract its name and input.
6. Execute the corresponding Python function.
7. Print the execution result.

At this stage, focus on executing one tool request.

### Step 5 — Return the result to Claude

After executing the Python function, send a new user message containing the tool result.

Understand the required structure:

```python
{
    "type": "tool_result",
    "tool_use_id": tool_use_block.id,
    "content": str(tool_output)
}
```

Understand why the tool result must be linked to the original request.

### Step 6 — Receive Claude's final response

After returning the tool result, make another Messages API request.

Inspect the response.

Observe how Claude uses the Python function's output to answer the original user request.

Understand the difference between:

- Tool request
- Tool execution
- Tool result
- Final assistant response

### Step 7 — Handle multiple tool calls

Now extend the application to handle multiple tool-use blocks returned in a single Claude response.

For each requested tool:

1. Extract the tool name.
2. Extract the input.
3. Execute the corresponding function.
4. Capture its output.
5. Return a matching `tool_result`.

Do not assume that Claude will always request only one tool.

### Step 8 — Handle tool execution errors

Create:

```text
demos/
└── p3_tool_error_handling.py
```

Test these scenarios:

- Requested filename does not exist.
- Unsupported tool name.
- Missing required argument.
- Invalid input type.
- Python function raises an exception.

Understand the difference between an API error and a tool execution error.

When a tool execution fails, return an appropriate tool result with:

```python
{
    "type": "tool_result",
    "tool_use_id": tool_use_block.id,
    "content": "The requested file was not found.",
    "is_error": True
}
```

Your application should catch expected exceptions and return useful error information rather than crashing.

### Step 9 — Implement the complete tool execution cycle

Create:

```text
demos/
└── p3_tool_execution_loop.py
```

Implement the complete flow:

1. Receive the user request.
2. Send the request and tool definitions to Claude.
3. Inspect Claude's response.
4. Check whether Claude requested a tool.
5. Execute the requested tools.
6. Return tool results.
7. Send the updated conversation back to Claude.
8. Continue until Claude produces a final response.

Understand why this is the foundation of an agent loop.

**Important:** This lab introduces the basic loop. Advanced loop controls, maximum iterations and more complex agent orchestration can be explored in the Agent Development module.

## 5. Practical challenges

**Challenge 1:** Execute `list_files` and return the result to Claude.

**Challenge 2:** Allow Claude to call `read_file_head` after inspecting filenames.

**Challenge 3:** Handle two tool requests in one assistant response.

**Challenge 4:** Return an error result for a missing file and let Claude explain the failure to the user.

**Challenge 5:** Add logging so you can see which tool was requested and what result was returned.

## 6. Knowledge check

1. Who executes the Python function when Claude requests a tool?
2. What does a `tool_use` block represent?
3. Why is `tool_use_id` important?
4. What happens if the application does not return a matching tool result?
5. How can an application execute multiple tool requests?
6. What is the purpose of `is_error`?
7. What is the difference between an API error and a tool execution error?
8. Why does the application send another request to Claude after tool execution?
9. How does this process form the foundation of an agent loop?

## 7. Expected outcome

At the end of this lab, you should have a working Python tool execution mechanism.

Claude should be able to request a tool, your application should execute it, and the returned result should be available to Claude for generating its final response.

**Key takeaway:** Claude requests tools, your application executes them, and Claude uses the returned results to continue the conversation.

