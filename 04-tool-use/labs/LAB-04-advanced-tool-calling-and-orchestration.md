

# LAB 04 — Advanced Tool Calling and Orchestration

**Module:** 04 – Tool Use  
**Level:** Intermediate  
**Language:** Python  
**API:** Claude Messages API  
**Project:** Sortly  
**Estimated duration:** 90–120 minutes

## 1. Learning objectives

By the end of this lab, you should be able to:

1. Understand why applications need to handle multiple tool calls.
2. Identify multiple `tool_use` blocks in one Claude response.
3. Understand sequential versus parallel tool execution.
4. Identify independent and dependent tool operations.
5. Execute independent tool calls concurrently using Python.
6. Execute dependent tool calls in the correct order.
7. Return multiple tool results in one message.
8. Preserve the conversation history across multiple tool-use rounds.
9. Understand how to control parallel tool execution.

## 2. Prerequisites

Before starting:

- Complete Labs 1, 2 and 3.
- Understand Python functions and dictionaries.
- Understand the Messages API.
- Understand `tool_use` and `tool_result`.
- Have a working Sortly project.

## 3. Lab scenario

Asha wants to organize her workspace.

She asks:

> Check my electricity bills, rent receipt and SIP statement. Tell me what financial documents are available.

Sortly has tools such as:

- `list_files`
- `read_file_head`

Claude may decide to inspect several documents.

Instead of requesting one file at a time, Claude may request multiple independent tool calls in a single response.

Your application now needs to handle those requests efficiently.

**The central question: Should every tool call execute sequentially, or can some execute in parallel?**

## 4. Hands-on exercises

### Step 1 — Understand multiple tool calls

Review how one Claude response can contain multiple `tool_use` blocks.

For example:

```text
Assistant response
│
├── tool_use: read electricity_bill_july.txt
├── tool_use: read rent_receipt_july.txt
└── tool_use: read sip_statement_q2.txt
```

Understand:

- Why Claude can request multiple tools.
- Why your application must inspect every content block.
- Why processing only the first tool call is insufficient.

### Step 2 — Understand sequential execution

Create a simple Python example that executes three file-reading operations one after another.

Conceptual flow:

```text
Read electricity bill
        |
        v
Read rent receipt
        |
        v
Read SIP statement
```

Observe how the application waits for each operation to finish before starting the next.

Understand when sequential execution is appropriate.

### Step 3 — Understand parallel execution

Now learn how Python's `concurrent.futures` module can execute independent operations concurrently.

Explore:

- `ThreadPoolExecutor`
- `submit()`
- `as_completed()`
- `future.result()`

Create a demonstration that reads three independent documents concurrently.

Compare its execution behavior with Step 2.

### Step 4 — Identify independent and dependent operations

Consider these examples:

| Operation | Execution strategy |
|---|---|
| Read three unrelated documents | Parallel |
| Read a file, then rename that file | Sequential |
| List files, then inspect a selected file | Sequential |
| Read two unrelated bills | Parallel |
| Move a file, then verify its new location | Sequential |

Understand why parallel execution is not always the best choice.

Operations that modify shared state or depend on previous results require additional care.

### Step 5 — Process multiple tool-use blocks

Create:

```text
demos/
└── p4_multiple_tool_calls.py
```

Implement the following:

1. Send a user request to Claude.
2. Provide multiple tool definitions.
3. Receive Claude's response.
4. Extract every `tool_use` block.
5. Inspect the requested tool names and arguments.
6. Execute the operations using your selected strategy.
7. Collect the results.

Do not assume that Claude will always return multiple tool calls. Your implementation must also handle zero or one tool call.

### Step 6 — Return multiple tool results

For every tool-use request, create a corresponding result.

Example conceptual structure:

```python
results = [
    {
        "type": "tool_result",
        "tool_use_id": first_tool_id,
        "content": first_result
    },
    {
        "type": "tool_result",
        "tool_use_id": second_tool_id,
        "content": second_result
    }
]
```

Understand these requirements:

- Every tool call needs a matching result.
- Each result must use the correct `tool_use_id`.
- Return all results from the batch together in one user message.
- Place all `tool_result` blocks before any text content in that message.

### Step 7 — Implement parallel tool execution

Create:

```text
demos/
└── p4_parallel_tool_execution.py
```

Use `ThreadPoolExecutor` to execute independent read operations.

Your implementation should:

1. Receive multiple tool requests.
2. Submit independent operations to the executor.
3. Collect their results.
4. Preserve the association between each result and its original tool-use ID.
5. Return all results to Claude together.

Do not parallelize file modifications simply because multiple calls are available.

### Step 8 — Implement dependent tool execution

Create:

```text
demos/
└── p4_sequential_tool_execution.py
```

Demonstrate a dependent workflow:

1. List the available files.
2. Select a filename.
3. Read that file.
4. Decide whether it should be moved.
5. Move it.
6. Verify the result.

Understand why the second operation depends on the first operation's output.

### Step 9 — Understand multiple rounds of tool use

A single tool-use response does not necessarily finish the task.

Claude may request another tool after receiving the first batch of results.

For example:

```text
User request
     |
     v
Claude requests tools
     |
     v
Application executes tools
     |
     v
Results returned to Claude
     |
     v
Claude requests another tool
     |
     v
Application executes it
     |
     v
Claude final response
```

Understand why the application must preserve conversation history between API calls.

### Step 10 — Understand controlling parallel tool use

Explore the `disable_parallel_tool_use` setting inside the `tool_choice` object.

Understand how to restrict Claude to at most one tool call per response when using `auto`.

Experiment with the setting and compare the responses.

## 5. Practical challenges

**Challenge 1:** Read three financial documents concurrently.

**Challenge 2:** Compare sequential and parallel execution times.

**Challenge 3:** Build a workflow that lists files before reading a selected file.

**Challenge 4:** Handle multiple tool calls where one execution fails and the others succeed.

**Challenge 5:** Return every tool result with its correct `tool_use_id`.

**Challenge 6:** Prevent dependent file operations from executing concurrently.

## 6. Knowledge check

1. Can Claude return multiple `tool_use` blocks in one response?
2. Who decides how the requested tools are executed?
3. What is the difference between sequential and parallel execution?
4. When should tools execute concurrently?
5. Why should file modifications generally be handled more carefully than independent read operations?
6. Why must all results from a parallel batch be returned together?
7. What happens if one tool in a batch fails?
8. Why must conversation history be preserved?
9. What is the purpose of `disable_parallel_tool_use`?

## 7. Expected outcome

At the end of this lab, you should have a Python application capable of processing multiple tool calls, executing independent operations concurrently, and handling dependent operations sequentially.

**Key takeaway:** Efficient tool orchestration is not about executing everything in parallel. It is about selecting the correct execution strategy based on dependencies, side effects and application requirements.

