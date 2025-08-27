# Mermaid Rules Process for AI

**Version**: 1.0  
**Date Created**: 2025-01-06  
**Date Modified**: 2025-01-06

This document explains the systematic process for solving Mermaid diagram markdown conflicts for the next AI to continue this work.

## The Problem

### Context

We are creating comprehensive documentation for WordPress environments using SP Manager. The documentation includes Mermaid diagrams that contain real-world content like URLs, email addresses, file paths, and markdown formatting.

### Core Issue

Mermaid diagrams fail to render when they contain certain characters that conflict with markdown syntax. These failures manifest as:

- "Unsupported markdown" errors
- Parse errors with specific character positions
- Diagrams showing as raw unrendered code in HTML output

### Impact

Without proper escaping rules, our technical documentation becomes unusable because the diagrams don't render, making the content incomplete and unprofessional.

## Our Systematic Process

### Phase 1: Problem Identification ✅ COMPLETE

1. **Initial Discovery**: User noticed Mermaid diagrams with URLs and bullet points causing "unsupported markdown" errors
2. **Scope Definition**: Created comprehensive test file covering ALL possible markdown conflicts (9 test categories)
3. **Test Categories**:
   - Test 1: URLs and Links
   - Test 2: Markdown Formatting (**bold**, _italic_, ~~strike~~, _underline_)
   - Test 3: Lists and Bullets (-, \*, +, 1.)
   - Test 4: Headers and Code (#, ##, `)
   - Test 5: Links and References ([text](url))
   - Test 6: File Paths (/var/www, C:\Program Files)
   - Test 7: Special Characters ($, %, &, !, ?, :)
   - Test 8: Tables and HTML (|, <div>, >)
   - Test 9: Complex Combined (all problems together)

### Phase 2: Testing Infrastructure ✅ COMPLETE

1. **Created comprehensive test file**: `/Users/johnzealand-doyle/Projects/Save Point Pty Ltd/SP-Manager/comprehensive-mermaid-test.md`
2. **Validation method**: Uses VS Code Markdown Preview Enhanced to render to HTML
3. **Success criteria**: Diagrams must render without "Unsupported markdown" errors AND without visible escape characters

### Phase 3: Systematic Problem Solving ✅ IN PROGRESS

**CRITICAL USER WORKFLOW**:

1. User examines rendered HTML output (`comprehensive-mermaid-test.html`)
2. User identifies which parts are failing vs working
3. AI attempts solution for specific failing elements
4. User validates results by checking HTML output
5. **ONLY AFTER USER APPROVAL**: AI updates `Mermaid Rules.md` staging document
6. Repeat until 100% success rate achieved for that test

### Phase 4: Rule Documentation ✅ ONGOING

**Two-Stage Documentation System**:

1. **Staging Area**: `Mermaid Rules.md` - Only 100% validated rules
2. **Final Implementation**: Rules will eventually go to global `Claude.md`

## Current Progress Status

### ✅ COMPLETED TESTS (100% Success Rate)

#### Test 1: URLs and Links ✅

- **Problem**: URLs with `://` and email addresses with `@` symbols cause parsing failures
- **Solutions**:
  - Replace `@` with `&commat;` HTML entity
  - Remove `://` from URLs or use simplified versions
- **Working**: `user&commat;email.com` renders as `user@email.com`

#### Test 2: Markdown Formatting ✅

- **Problem**: Markdown characters (`**`, `*`, `~~`, `_`) cause parsing failures
- **Solution**: Use Markdown Strings with `htmlLabels: false`
- **Syntax**: `["`formatted text`"]` with YAML frontmatter
- **Key Rules**:
  - Bold/Italic: Standard markdown works (`**bold**`, `*italic*`)
  - Strikethrough: Use HTML `<s>text</s>` (markdown `~~` fails)
  - Underline: Use HTML `<u>text</u>` (markdown `_` creates italic)

### ⏳ REMAINING TESTS (Need AI Continuation)

- Test 3: Lists and Bullets - PENDING
- Test 4: Headers and Code - PENDING
- Test 5: Links and References - PENDING
- Test 6: File Paths - PENDING
- Test 7: Special Characters - PENDING
- Test 8: Tables and HTML - PENDING
- Test 9: Complex Combined - PENDING

## Critical Instructions for Next AI

### DO NOT DO THESE THINGS

1. **NEVER update `Mermaid Rules.md` without user approval** - User was extremely clear about this
2. **NEVER assume your solution works** - Always wait for user validation via HTML output
3. **NEVER remove content to "fix" problems** - User wants actual solutions, not avoidance
4. **NEVER commit anything to global `Claude.md`** - Only staging area until all 9 tests complete

### DO THESE THINGS

1. **Follow the exact process**: User checks HTML → Reports issues → AI fixes specific problems → User validates → AI updates rules ONLY after approval
2. **Focus on one test at a time** - Don't jump ahead to multiple tests
3. **Test incrementally** - Make small changes and get user feedback
4. **Document failed approaches** - Track what doesn't work to avoid repetition

### Working Pattern Examples

- **@ Symbol**: `&commat;` works, `\\@`, `&#64;`, `\u0040`, single quotes, parentheses all failed
- **Markdown Strings**: Need YAML frontmatter + `["`text`"]` syntax + `htmlLabels: false`
- **Strikethrough**: HTML `<s>` works, markdown `~~` never works

### User Communication Style

- User is direct and expects precision
- User validates all solutions personally via HTML output
- User has zero tolerance for premature rule updates
- User wants actual rendering of special characters, not text replacements

## Next Steps for Continuing AI

1. **Read current test status** from `comprehensive-mermaid-test.md`
2. **Check HTML output** at `comprehensive-mermaid-test.html`
3. **Ask user** which test to work on next (likely Test 3: Lists and Bullets)
4. **Follow the systematic process** outlined above
5. **Only update staging rules** after user confirms 100% success

## Files You Need to Work With

- **Test File**: `/Users/johnzealand-doyle/Projects/Save Point Pty Ltd/SP-Manager/comprehensive-mermaid-test.md`
- **HTML Output**: `/Users/johnzealand-doyle/Projects/Save Point Pty Ltd/SP-Manager/comprehensive-mermaid-test.html`
- **Staging Rules**: `/Users/johnzealand-doyle/Projects/Save Point Pty Ltd/SP-Manager/Mermaid Rules.md`
- **This Process Doc**: `/Users/johnzealand-doyle/Projects/Save Point Pty Ltd/SP-Manager/Mermaid Rules Process for AI.md`

## Success Metrics

- **100% rendering success** for each test category
- **Zero visible escape characters** in final output
- **Actual special characters displayed** (not text replacements)
- **User approval** before any rule documentation

**Remember**: The user is the final validator. Your job is to propose solutions, not decide if they work. Wait for explicit user approval before documenting any rules.
