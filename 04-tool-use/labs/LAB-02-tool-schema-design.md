

# LAB 02 — Designing Tool Schemas

**Module:** 04 – Tool Use  
**Level:** Beginner to Intermediate  
**Language:** Python  
**API:** Claude Messages API  
**Project:** Sortly  
**Estimated duration:** 60–90 minutes

## 1. Learning objectives

By the end of this lab, you should be able to:

1. Understand what a tool schema is.
2. Understand the relationship between Python functions and JSON schemas.
3. Define tools using the Anthropic Messages API format.
4. Design meaningful tool names and descriptions.
5. Define required and optional parameters.
6. Understand JSON Schema data types and constraints.
7. Understand how Claude uses tool descriptions to select tools.
8. Understand the `tool_choice` parameter.
9. Recognize common mistakes in tool schema design.

## 2. Prerequisites

Before starting:

- Complete Lab 1.
- Python 3.10+
- Basic Python functions and dictionaries.
- Basic JSON understanding.
- Anthropic API key.
- Familiarity with Claude Messages API.

## 3. Lab scenario

Asha's Sortly application currently has a `list_files` tool.

But she now wants Claude to perform more operations.

For example:

- Find all files.
- Read the contents of a file.
- Move a file into a category.
- Rename a file.

We need to describe these capabilities to Claude.

The question is:

**How can we communicate the purpose, inputs and expected structure of each tool to Claude?**

The answer is tool schemas.

## 4. Hands-on exercises

### Step 1 — Understand the anatomy of a tool definition

Review the following example:

```python
tools = [
    {
        "name": "list_files",
        "description": "List files available in the Sortly workspace.",
        "input_schema": {
            "type": "object",
            "properties": {},
            "required": []
        }
    }
]
```

Understand the responsibility of:

- `name`
- `description`
- `input_schema`
- `type`
- `properties`
- `required`

**Your task:** Explain why each property exists.

### Step 2 — Understand JSON Schema data types

Explore common types:

| Type | Example |
|---|---|
| string | `"report.txt"` |
| integer | `10` |
| number | `10.5` |
| boolean | `true` |
| array | `["finance", "work"]` |
| object | `{"name": "Asha"}` |

Understand how these types describe the expected tool input.

### Step 3 — Design a file-reading tool

Design a tool called `read_file_head`.

It should accept:

- `filename`: string
- `max_lines`: integer

Example input:

```json
{
  "filename": "rent_receipt_july.txt",
  "max_lines": 5
}
```

Define the schema with:

- A meaningful description.
- Appropriate data types.
- Required fields.
- A reasonable description of the maximum number of lines.

### Step 4 — Design a file-moving tool

Design a tool called `move_file`.

It should accept:

- `filename`
- `category`

Supported categories:

- finance
- work
- personal
- misc

Explore the JSON Schema `enum` keyword to restrict the accepted categories.

Understand why an enum is useful for predictable inputs.

### Step 5 — Design a file-renaming tool

Design a tool called `rename_file`.

It should accept:

- `old_name`
- `new_name`

Think about how you would describe each field so Claude understands the difference between the current filename and the proposed filename.

### Step 6 — Build a central tool-definition module

Create:

```text
core/
└── tool_schemas.py
```

Keep the tool definitions in one place.

Create schemas for:

1. `list_files`
2. `read_file_head`
3. `move_file`
4. `rename_file`

Do not implement the actual execution logic in this module.

The purpose is to separate tool descriptions from tool implementations.

### Step 7 — Inspect the generated tool definitions

Create:

```text
demos/
└── p2_inspect_tool_schemas.py
```

Print each tool's:

- Name
- Description
- Input schema
- Required parameters

Run:

```bash
python demos/p2_inspect_tool_schemas.py
```

Check whether the definitions are understandable and whether the inputs are clearly documented.

### Step 8 — Understand tool selection

Explore the `tool_choice` parameter in the Messages API.

Understand these options:

| Option | Purpose |
|---|---|
| `auto` | Claude decides whether to use a tool. |
| `any` | Claude must use one of the provided tools. |
| `tool` | Claude must use the specifically named tool. |
| `none` | Claude must not use a tool. |

Experiment with `auto` and `any`.

Observe the difference in Claude's response.

### Step 9 — Understand schema validation versus application validation

Important distinction:

A JSON schema describes the expected inputs. It does not automatically execute your Python validation logic.

Your application must still validate incoming arguments before executing a tool.

For example:

- Is the filename valid?
- Does the file exist?
- Is the requested category supported?
- Is `max_lines` within the allowed range?

## 5. Practical challenges

**Challenge 1:** Create a tool schema for counting files in a category.

**Challenge 2:** Create a tool schema for searching filenames using a keyword.

**Challenge 3:** Improve an unclear tool description and explain why your new description is better.

**Challenge 4:** Identify missing required fields and incorrect data types in sample tool inputs.

## 6. Knowledge check

1. What is the purpose of `input_schema`?
2. What is the difference between `properties` and `required`?
3. Why should tool descriptions be specific?
4. What does the `enum` keyword do?
5. Does defining a JSON schema execute the corresponding Python function?
6. What is the difference between `auto`, `any` and `none`?
7. Why should the application validate tool inputs even when a schema exists?

## 7. Expected outcome

You should have a central Python module containing reusable tool schemas for the Sortly application.

You should also understand how Claude uses these schemas to understand available capabilities and generate structured tool inputs.

**Key takeaway:** A tool schema is the contract that communicates a tool's name, purpose and expected inputs to Claude.

