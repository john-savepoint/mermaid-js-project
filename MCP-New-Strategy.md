# MCP Preprocessor - NEW STRATEGY

**Date Created**: 2025-01-15  
**Problem**: HTML entities don't render correctly with `htmlLabels: false`

## The Fundamental Problem

We have a conflict between two Mermaid modes:

1. **Regular Mode** (`htmlLabels: true` - default):
   - HTML entities (`&quot;`, `&colon;`, etc.) render correctly
   - BUT Markdown Strings syntax with backticks breaks
   - Can't use `["`text`"]` syntax

2. **Markdown Strings Mode** (`htmlLabels: false`):
   - Markdown formatting works (`**bold**`, `*italic*`)
   - Backtick syntax `["`text`"]` works
   - BUT HTML entities are shown literally, not rendered

## Critical Discovery

The Mermaid Rules document might be showing ASPIRATIONAL behavior, not actual working code. When it says `&commat;` "renders as @", this might not actually work with `htmlLabels: false`.

## New Strategy Options

### Option 1: Use Different Syntax for Different Cases

- For simple nodes without special characters: Use regular syntax
- For complex nodes with formatting: Use Markdown Strings
- Never mix the two approaches

### Option 2: Character Substitution Instead of Escaping

Instead of escaping problematic characters, replace them:
- `@` → `[at]` 
- `:` in URLs → use shortened URLs or descriptive text
- Remove or simplify problematic content

### Option 3: Use Unicode Characters

Some Unicode characters might work where ASCII doesn't:
- Try Unicode alternatives for special characters
- Test if these render correctly

### Option 4: Restructure Content

Instead of trying to display exact URLs and emails:
- Use descriptive labels: "API Endpoint" instead of the full URL
- Use simplified versions: "user[at]email" instead of "user@email.com"
- Move complex content to documentation outside the diagram

## Immediate Test Needed

We need to test what ACTUALLY works:

1. Test HTML entities with default `htmlLabels: true`
2. Test Markdown Strings with `htmlLabels: false` WITHOUT entities
3. Find a working combination

## Proposed Solution

**Two-mode preprocessor**:

1. **Detect content complexity**:
   - If node has formatting needs (`**bold**`, `*italic*`, etc.) → Use Markdown Strings mode
   - If node has special characters but no formatting → Use regular mode with entities

2. **Mode-specific processing**:
   - **Regular mode**: Apply HTML entities, no YAML frontmatter
   - **Markdown mode**: No HTML entities, use character substitution, add YAML frontmatter

3. **Character handling**:
   - In Markdown mode: Replace problematic characters with safe alternatives
   - In Regular mode: Use HTML entities

This way, each node uses the most appropriate mode for its content.