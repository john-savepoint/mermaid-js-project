# Test Cases for Enhanced Mermaid MCP Server

This file contains test cases to verify the MCP server correctly applies all 10 validated rules.

## Test 1: URLs and @ Symbols

Input:
```
graph TB
    A["Email: user@email.com"]
    B["URL: https://example.com"]
```

Expected (after preprocessing):
```
graph TB
    A["Email: user&commat;email.com"]
    B["URL: https&colon;//example.com"]
```

## Test 2: Markdown Formatting

Input:
```
graph TB
    A["`**Bold** and *italic* text`"]
```

Expected (with YAML added):
```
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    A["`**Bold** and *italic* text`"]
```

## Test 3: Lists and Bullets

Input:
```
graph TB
    A["- First item"]
    B["* Second item"]
    C["1. Numbered item"]
```

Expected:
```
graph TB
    A["&minus; First item"]
    B["&ast; Second item"]
    C["1&period; Numbered item"]
```

## Test 4: Headers and Code

Input:
```
graph TB
    A["# Main Header"]
    B["`code snippet`"]
```

Expected:
```
graph TB
    A["**Main Header**"]
    B["<code>code snippet</code>"]
```

## Test 5: Links and References

Input:
```
graph TB
    A["<https://example.com>"]
    B["[Click here](https://example.com)"]
```

Expected:
```
graph TB
    A["&lt;https&colon;//example.com&gt;"]
    B["[Click here]&lpar;https&colon;//example.com&rpar;"]
```

## Test 8: Tables and HTML

Input:
```
graph TB
    A["Name | Age"]
    B["<div class="content">HTML</div>"]
```

Expected:
```
graph TB
    A["Name &verbar; Age"]
    B["&lt;div class=&quot;content&quot;&gt;HTML&lt;/div&gt;"]
```

## Test 9: Complex Combined

Input (complex node with multiple elements):
```
graph TB
    A["`Complex:
admin@site.com
https://api.example.com/v1
- List item
# Header
`code block`
Price: $29.99`"]
```

Expected (with HTML anchors for complex content):
```
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    A["`Complex:
<a href="mailto:admin@site.com">admin@site.com</a>
<a href="https://api.example.com/v1">https://api.example.com/v1</a>
&minus; List item
**Header**
<code>code block</code>
Price: $29.99`"]
```

## Test 10: URLs in Code Blocks

Input:
```
graph TB
    A["`<code>http://localhost:5678</code>`"]
    B["`<code>{"key": "value"}</code>`"]
```

Expected:
```
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    A["`<code>http&colon;&frasl;&frasl;localhost&colon;5678</code>`"]
    B["`<code>{&quot;key&quot;: &quot;value&quot;}</code>`"]
```

## How to Test

1. The MCP server has been modified to automatically apply these rules
2. When you use the mcp-mermaid tool, it will preprocess your content
3. The preprocessor will:
   - Escape special characters using HTML entities
   - Convert markdown headers to bold/italic
   - Handle URLs and emails appropriately
   - Add YAML frontmatter when needed
   - Apply special escaping for content in code blocks

## Status

✅ All 10 test rules have been implemented in the preprocessor
✅ The MCP server has been modified to use the preprocessor
✅ The changes are live in your current installation

The server will now automatically produce syntactically correct Mermaid diagrams!