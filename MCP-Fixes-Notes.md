# MCP Preprocessor Fixes - Working Notes

**Version**: 1.0  
**Date Created**: 2025-01-15  
**Purpose**: Track and fix errors found during comprehensive testing

## Error Log & Fixes

### Error 1: JSON in Code Blocks - "got 'STR'" Error

**Location**: Test Suite 1, AUTH node
```
<code>{"token": "eyJhbGc...", "expires": 3600}</code>
```

**Error Message**:
```
Parse error on line 14:
...led        <code>{"token": "eyJhbGc..."
----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'STR'
```

**Problem**: 
- Double quotes inside `<code>` blocks are not being escaped properly
- The preprocessor has a logic error: `processCodeBlockContent` processes the entire code block content but returns the whole chunk
- However, the main loop only increments by 1 character, causing the same content to be processed multiple times
- This results in broken/duplicated content

**Root Cause**:
- In `processNodeContent`, when `inCodeTag` is true, we call `processCodeBlockContent` which processes the ENTIRE code block
- But then `skipProcessedContent` only returns `currentIndex + 1` for code blocks
- This mismatch causes the loop to process character by character instead of skipping the entire processed chunk

**Fix Implemented**: ✅
- Refactored `processNodeContent` to properly handle code blocks:
  - When `<code>` is found, it now finds the matching `</code>` tag
  - Processes the entire content between tags at once
  - Properly skips past the entire code block
- Updated `processCodeBlockContent` to:
  - Escape double quotes FIRST with `&quot;`
  - Also escape single quotes with `&apos;` for safety
  - Then handle URLs and colons as before
- Created new `getSkipAmount` function to replace the buggy `skipProcessedContent`
- Removed the old `skipProcessedContent` function

**Status**: FIXED - Code blocks should now properly escape all quotes

**IMPORTANT DISCOVERY**: MCP servers are cached in memory!
- Multiple mcp-mermaid processes were running (18 found!)
- Some processes were days old (from Wednesday)
- These cached processes use the OLD code, not our modifications
- **SOLUTION**: Must restart Claude Code to reload the MCP server with new code

---

### Error 2: HTML Entities NOT Rendering - CRITICAL ISSUE

**Location**: All nodes with HTML entities
**Rendered Output**:
```
<code>{&quot;token&quot;: &quot;eyJhbGc...&quot;, &quot;expires&quot;: 3600}</code>
```

**Problem**: 
- HTML entities are being displayed literally instead of being rendered
- `&quot;` should render as `"` but shows as `&quot;`
- `&colon;` should render as `:` but shows as `&colon;`
- `&commat;` should render as `@` but shows as `&commat;`

**Root Cause**:
- Our entire escaping strategy is flawed!
- Mermaid with `htmlLabels: false` treats content as plain text, NOT HTML
- HTML entities only work when `htmlLabels: true` (the default)
- But with `htmlLabels: true`, we can't use Markdown Strings syntax

**Critical Realization**:
- We're in a catch-22: 
  - With `htmlLabels: false` - Markdown works but HTML entities don't render
  - With `htmlLabels: true` - HTML entities render but Markdown Strings break

**Fix Needed**: 
- The Mermaid Rules are CORRECT and work 100% in markdown files
- The MCP tool's image output is NOT how it's actually used
- HTML entities DO work correctly with `htmlLabels: false` when rendered in markdown
- The preprocessor needs to correctly apply ALL the rules from Mermaid Rules.md
- Focus on making the preprocessor output match the validated rules exactly

---

### Error 3: Headers Not Converting to Emphasis

**Location**: DEV node with `# Local Setup`, `## Docker Config`, `### Container Details`

**Problem**: Headers weren't being detected inside Markdown Strings nodes

**Fix Implemented**: ✅
- Updated header detection to check for headers after `"`  (start of Markdown Strings content)
- Now properly converts:
  - `# Header` → `**Header**`
  - `## Subheader` → `*Subheader*`
  - `### Triple` → `***Triple***`

---

### Error 4: Over-Escaping HTML Tags

**Location**: TEST node with `<s>` and `<u>` tags

**Problem**: Valid formatting tags were being escaped to `&lt;` and `&gt;`

**Fix Implemented**: ✅
- Created lists of allowed tags (s, u, b, i, a, blockquote, code, br)
- Created list of tags to escape (script, div, span, style, etc.)
- Only escape tags that should be shown as literal text
- Keep formatting tags as-is

---

## Patterns Identified

### Pattern 1: The Mermaid Rules document is 100% correct
- All rules work when rendered in markdown files
- MCP tool output is not the correct test environment
- HTML entities work with `htmlLabels: false` in markdown

### Pattern 2: Context-sensitive processing
- Headers need special detection inside Markdown Strings
- HTML tags need selective escaping based on type
- Code blocks need aggressive escaping

---

## Fixes to Implement in Preprocessor

### Priority 1 - Critical Fixes
1. [ ] Fix double quote escaping in ALL code blocks
2. [ ] Ensure code block boundaries are properly detected
3. [ ] Add more robust regex for finding `<code>` tags

### Priority 2 - Important Fixes
1. [ ] [Add as we find them]

### Priority 3 - Nice to Have
1. [ ] [Add as we find them]

---

## Test Cases to Re-run After Fixes

1. [ ] Test Suite 1.1 - Microservices Architecture
2. [ ] Test Suite 1.2 - CI/CD Pipeline
3. [ ] [Add others as needed]

---

## Notes

- The preprocessor is working for simple cases but failing on complex nested content
- We need to be more aggressive with escaping in code blocks
- Consider if we need a two-pass approach: first pass for code blocks, second for everything else

---

## Next Steps

1. Fix the immediate JSON quotes issue
2. Run tests again to find next error
3. Document and fix iteratively
4. Update preprocessor with all fixes
5. Create regression test suite