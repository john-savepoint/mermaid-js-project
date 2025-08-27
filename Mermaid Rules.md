# Mermaid Rules - Staging Area

**Version**: 1.0  
**Date Created**: 2025-01-06  
**Date Modified**: 2025-01-06  

This document serves as a staging area for Mermaid escaping rules before committing them to Claude.md. Only rules that achieve 100% success rate should be promoted.

## Validated Rules

### Test 1: URLs and @ Symbols ✅

**Problem**: URLs with `://` and email addresses with `@` symbols cause Mermaid parsing to fail with "unsupported markdown" errors.

**Solutions**:

1. **@ Symbol**: Use HTML named entity `&commat;`
   - ❌ `user@email.com` → Causes parsing failure
   - ✅ `user&commat;email.com` → Renders as `user@email.com`

2. **URLs with ://**: Use HTML entity `&colon;` for colon
   - ❌ `https://example.com` → Causes parsing failure
   - ✅ `https&colon;//example.com` → Renders as `https://example.com`

3. **Combined Nodes vs Individual Nodes**:
   - **Combined nodes** (multi-line): Must use Markdown Strings with YAML frontmatter
   - **Individual nodes**: Can use regular syntax with HTML entities

**Working Example**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    A["`URLs:
https&colon;//example.com
user&commat;domain.com
http&colon;//localhost:3000`"]
    B["https&colon;//direct.url.com"]
    C["user&commat;email.com"]
    D["http&colon;//localhost:8080"]
    E["ftp&colon;//files.example.org"]
```

**Rule Summary**:
- Replace `@` with `&commat;` in all node labels
- Replace `:` with `&colon;` to preserve `://` in URLs
- **Multi-line nodes**: MUST use Markdown Strings `["`content`"]` with `htmlLabels: false`
- **Single-line nodes**: Can use regular syntax `["content"]` with HTML entities
- YAML frontmatter required when using Markdown Strings syntax

### Test 2: Markdown Formatting ✅

**Problem**: Markdown formatting characters (`**`, `*`, `~~`, `_`) cause parsing failures when used directly in node labels.

**Solutions**:

1. **Use Markdown Strings with htmlLabels: false**
   - Add YAML frontmatter configuration:
   ```yaml
   ---
   config:
     flowchart:
       htmlLabels: false
   ---
   ```

2. **Formatting Rules**:
   - ✅ **Bold**: `**text**` works within Markdown Strings `["`**Bold**`"]`
   - ✅ **Italic**: `*text*` works within Markdown Strings `["`*Italic*`"]`
   - ✅ **Strikethrough**: Use HTML `<s>text</s>` within Markdown Strings `["`<s>Strike</s>`"]`
   - ✅ **Underline**: Use HTML `<u>text</u>` within Markdown Strings `["`<u>Underline</u>`"]`

**Working Example**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    B["`Formatting:
**Bold text**
*Italic text*
<s>Strikethrough</s>
<u>Underline</u>`"]
    C["`**Bold start**`"]
    D["`*Italic start*`"]
    E["`<s>Strike start</s>`"]
    F["`<u>Underline start</u>`"]
    G["`<u><b>Bold Underline start</b></u>`"]
```

**Rule Summary**:
- Use Markdown Strings syntax: `["`text`"]` with `htmlLabels: false`
- Bold/Italic: Use standard markdown `**bold**`, `*italic*`
- Strikethrough: Use HTML `<s>text</s>` (markdown `~~` doesn't work)
- Underline: Use HTML `<u>text</u>` (markdown `_` creates italic)

### Test 3: Lists and Bullets ✅

**Problem**: List and bullet characters (`-`, `*`, `+`, `1.`) at the start of node labels cause parsing failures.

**Solution**: Use HTML entities for problematic list characters

**HTML Entity Replacements**:
- ✅ **Dash**: `-` → `&minus;` renders as `-`
- ✅ **Asterisk**: `*` → `&ast;` renders as `*`  
- ✅ **Plus**: `+` → `&plus;` renders as `+`
- ✅ **Period**: `.` → `&period;` renders as `.`
- ✅ **Bullet Point**: `•` → `&bullet;` renders as `•`

**Working Example**:
```mermaid
graph TB
    C["Lists:<br/>- First item<br/>* Second item<br/>+ Third item<br/>1. Numbered"]
    D["&minus; Dash start"]
    E["&ast; Asterisk start"] 
    F["&plus; Plus start"]
    G["1&period; Number start"]
    H["2&period; Second number"]
    I["&bullet; Bullet start"]
```

**Rule Summary**:
- Lists in combined nodes work naturally with `<br/>` tags
- Individual nodes starting with list characters need HTML entities
- Follow same pattern as `@` symbol (`&commat;`)

### Test 4: Headers and Code ✅

**Problem**: Headers (`#`, `##`, `###`) and code backticks (`` ` ``) cause lexical errors and parsing failures.

**Critical Discovery**: **Mermaid does NOT support markdown headers in node labels**
- Headers like `# Header`, `## Sub Header` render as literal `#` characters, NOT bigger text
- Backticks within Markdown Strings `["`content`"]` cause lexical errors due to delimiter conflicts

**Solutions**:

1. **Use Bold/Italic for Emphasis Instead of Headers**:
   - ❌ `# Header` → ✅ `**Header Text**` (renders as bold)
   - ❌ `## Sub Header` → ✅ `*Subheader Text*` (renders as italic)
   - ❌ `### Header` → ✅ `***Triple emphasis***` (renders as bold italic)

2. **Use HTML Tags for Code Formatting**:
   - ❌ `` `code snippet` `` → ✅ `<code>code snippet</code>`
   - ❌ `` ```block start``` `` → ✅ `<code>block start</code>`

**Working Example**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    D["`Text Content:
**Header Text**
*Subheader Text*
<code>code snippet</code>`"]
    I["`**Header start**`"]
    J["`*Subheader start*`"]
    K["`***Triple emphasis start***`"]
    L["`<code>code start</code>`"]
    M["`<code>block start</code>`"]
```

**Rule Summary**:
- **NEVER use markdown headers** (`#`, `##`, `###`) - they don't render as bigger text
- **Use bold/italic** for text emphasis: `**bold**`, `*italic*`, `***bold italic***`
- **Use HTML `<code>` tags** for code formatting instead of backticks
- **Avoid backtick conflicts** within Markdown Strings - use HTML alternatives

**Failed Approaches**:
- ❌ Headers: All `#` syntax renders as literal characters, not bigger text
- ❌ Nested backticks: `` `code` `` within `["`content`"]` causes lexical errors
- ❌ Code blocks: `` ```block``` `` syntax breaks parser due to delimiter confusion

### Test 5: Links and References ✅

**Problem**: Markdown link syntax with brackets `[]`, parentheses `()`, and angle brackets `<>` cause parsing failures.

**Solutions**:

1. **HTML Entities for Special Characters**:
   - ❌ `<URL>` → ✅ `&lt;URL&gt;` (angle brackets)
   - ❌ `[text](url)` → ✅ `[text]&lpar;url&rpar;` (parentheses)
   - ❌ `![alt](image)` → ✅ `![alt]&lpar;image&rpar;` (parentheses)

2. **Combined with Previous Solutions**:
   - Use `&colon;` for colons in URLs: `https&colon;//example.com`
   - Use `&commat;` for @ symbols in emails: `user&commat;domain.com`

3. **Reference Links Work Naturally**:
   - ✅ `[Reference link][ref1]` works without escaping

**Working Example**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    E["`Links:
[Click here]&lpar;https&colon;//example.com&rpar;
&lt;https&colon;//auto.link.com&gt;`"]
    N["`[Link start]&lpar;https&colon;//example.com&rpar;`"]
    O["`&lt;https&colon;//autolink.start&gt;`"]
    P["`[Reference link][ref1]`"]
    Q["`![Image link]&lpar;image.png&rpar;`"]
```

**Rule Summary**:
- **Angle brackets**: Use `&lt;` and `&gt;` for `<>` in autolinks
- **Parentheses**: Use `&lpar;` and `&rpar;` for `()` in markdown links
- **Reference links**: Brackets `[]` work fine without escaping
- **Must use Markdown Strings**: Links require `["`content`"]` with `htmlLabels: false`
- **Combine with URL/email rules**: Apply all HTML entities together

**Failed Approaches**:
- ❌ Direct `<URL>` syntax → Disappears (interpreted as HTML tag)
- ❌ Direct `[text](url)` syntax → Parsing conflicts with Mermaid node syntax
- ❌ Content removal or simplification → Violates rule to preserve exact content

### Test 6: File Paths ✅

**Problem**: File paths work fine in regular syntax, but break when mixed with YAML frontmatter and Markdown Strings.

**Critical Discovery**: **File paths themselves don't need escaping, but line break handling differs between syntax types**

**Solutions**:

1. **Two Working Approaches**:
   - ✅ **Regular Syntax (No YAML)**: Use `<br/>` for line breaks
   - ✅ **Markdown Strings (With YAML)**: Use natural newlines, NO `<br/>` tags

2. **Line Break Rules**:
   - ❌ `<br/>` + `htmlLabels: false` → "Unsupported markdown" errors
   - ✅ `<br/>` + regular syntax → Works perfectly
   - ✅ Natural newlines + Markdown Strings → Works perfectly

**Working Examples**:

**Regular Syntax (No YAML)**:
```mermaid
graph TB
    F["Paths:<br/>/var/www/html<br/>C:\\Program Files\\<br/>wp-config.php"]
    R["/var/www/html/index.php"]
```

**Markdown Strings (With YAML)**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    F["`Paths:
/var/www/html
C:\\Program Files\\
wp-config.php`"]
    R["`/var/www/html/index.php`"]
```

**Rule Summary**:
- **File paths work naturally** - no escaping needed for `/`, `\`, `.`, `~`, etc.
- **Never mix `<br/>` with `htmlLabels: false`** - causes "Unsupported markdown" errors
- **Choose one approach consistently**: Either all regular syntax OR all Markdown Strings with YAML
- **Line breaks**: `<br/>` for regular syntax, natural newlines for Markdown Strings

**Failed Approaches**:
- ❌ Mixing `<br/>` tags with Markdown Strings and `htmlLabels: false`
- ❌ Inconsistent syntax mixing within same diagram

### Test 7: Special Characters ✅

**Problem**: Testing if special characters (`$`, `%`, `&`, `!`, `?`, `:`) at the start of node labels cause parsing issues.

**Critical Discovery**: **Special characters work perfectly fine in Mermaid node labels**

**Test Results**:
- ✅ **All special characters work**: `$`, `%`, `&`, `!`, `?`, `:` at start of labels
- ✅ **No escaping needed**: Characters render exactly as expected
- ✅ **Works with and without quotes**: Both `[$Price]` and `["$Price"]` work fine
- ✅ **Works in both syntax types**: Regular syntax and Markdown Strings both handle special characters

**Working Examples**:

**Regular Syntax (No YAML)**:
```mermaid
graph TB
    G["Special:<br/>Price: $29.99<br/>Progress: 85%<br/>Math: 2 + 2 = 4"]
    W["$Price start"]
    X["%Progress start"]
    Y["&Ampersand start"]
    Z["!Exclamation start"]
    AA["?Question start"]
    BB[":Colon start"]
```

**Markdown Strings (With YAML)**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    G["`Special:
Price: $29.99
Progress: 85%
Math: 2 + 2 = 4`"]
    W["`$Price start`"]
    X["`%Progress start`"]
    Y["`&Ampersand start`"]
    Z["`!Exclamation start`"]
    AA["`?Question start`"]
    BB["`&colon;Colon start`"]
```

**Rule Summary**:
- **Special characters work naturally** - no escaping needed for `$`, `%`, `&`, `!`, `?`
- **Colon exception**: `:` should use `&colon;` in URLs (from Test 1), but works fine elsewhere
- **Both syntax types work**: Regular and Markdown Strings handle special characters identically
- **Quotes optional**: Can use with or without quotes based on preference

**Key Insight**: 
Unlike markdown parsers, Mermaid is very tolerant of special characters in node labels. The main conflicts come from **structural syntax** (brackets, parentheses, angle brackets) rather than **content characters**.

### Test 8: Tables and HTML ✅

**Problem**: Pipe characters (`|`) in table syntax and double quotes (`"`) in HTML attributes cause parse errors with Mermaid lexical analyzer.

**Critical Discovery**: **Mermaid parser has specific conflicts with pipe characters and double quotes, but these can be resolved with proper HTML entities**

**Parse Error Analysis**:
- **Pipe Characters**: Cause "got 'PIPE'" lexical errors in Mermaid parser
- **HTML Attribute Quotes**: Cause "got 'STR'" lexical errors in both regular and Markdown Strings syntax
- **Script/Comment Tags**: `<script>` and `<!--` get filtered out in YAML version when not escaped
- **HTML Tags**: Some HTML tags like `<div>` may be interpreted and hidden instead of displayed as literal text

**Solutions - HTML Entity Approach**:

1. **Pipe Characters**: Use `&verbar;` HTML entity
   - ❌ `Name | Age` (causes parse error)
   - ✅ `Name &verbar; Age` (renders as `Name | Age`)

2. **HTML Attribute Quotes**: Use `&quot;` HTML entity
   - ❌ `class="content"` (causes parse error)
   - ✅ `class=&quot;content&quot;` (renders as `class="content"`)

3. **Blockquotes**: Use HTML `<blockquote>` tags instead of markdown syntax
   - ❌ `> Blockquote` (renders as literal `>` character)
   - ✅ `<blockquote>Blockquote</blockquote>` (renders as actual blockquote)

4. **Script/Comment Tags**: Must escape angle brackets in YAML version
   - ❌ `<script>` and `<!--` (invisible/filtered in YAML)
   - ✅ `&lt;script&gt;` and `&lt;!--` (renders as literal text)

5. **HTML Tags as Literal Text**: Use escaped angle brackets to show HTML tags as text
   - ❌ `<div>HTML start` (may be interpreted as HTML and hidden)
   - ✅ `&lt;div&gt;HTML start` (renders as literal `<div>HTML start`)

**Working Examples**:

**Regular Syntax**:
```mermaid
graph TB
    H["Tables:<br/>Name &verbar; Age<br/>&lt;div&gt;content&lt;/div&gt;<br/>&lt;blockquote&gt;Blockquote&lt;/blockquote&gt;"]
    CC["&verbar;Table start"]
    II["&lt;div class=&quot;content&quot;&gt;Styled content&lt;/div&gt;"]
    FF["&lt;script&gt;Script start"]
    JJ["&lt;blockquote&gt;This is a blockquote with content&lt;/blockquote&gt;"]
```

**Markdown Strings + YAML**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    H["`Tables:
Name &verbar; Age
<div>content</div>
<blockquote>Blockquote</blockquote>`"]
    CC["`&verbar;Table start`"]
    DD["`&lt;div&gt;HTML start`"]
    II["`<div class=&quot;content&quot;>Styled content</div>`"]
    FF["`&lt;script&gt;Script start`"]
    JJ["`<blockquote>This is a blockquote with content</blockquote>`"]
```

**Rule Summary**:
- **Pipe characters**: Use `&verbar;` HTML entity to display `|` without parse conflicts
- **HTML attribute quotes**: Use `&quot;` HTML entity to display `"` in attributes
- **Blockquotes**: Use HTML `<blockquote>` tags for actual blockquote formatting
- **Script/comment tags**: Escape angle brackets with `&lt;` and `&gt;` in YAML version
- **HTML tags as text**: Use `&lt;` and `&gt;` to display HTML tags as literal text
- **Both syntax types work**: Regular and Markdown Strings both handle HTML entities correctly
- **HTML entities render correctly**: Display as intended characters, not literal entity text

**Failed Approaches**:
- ❌ Raw pipe characters: `|` causes "got 'PIPE'" errors
- ❌ Raw quotes in attributes: `"` causes "got 'STR'" errors
- ❌ Markdown blockquote syntax: `>` renders as literal character, not blockquote
- ❌ Unescaped script tags: `<script>` invisible in YAML version
- ❌ Raw HTML tags: May be interpreted and hidden instead of displayed as text

### Test 9: Complex Combined ✅

**Problem**: When multiple problematic elements (URLs, emails, links, lists, headers, code, special characters) are combined in a single complex node, they create cascading parsing failures that result in completely garbled output.

**Critical Discovery**: **Complex combined nodes require systematic application of ALL validated rules AND HTML anchor tag approach for links/URLs/emails**

**Parse Error Analysis**:
- **Cascading Failures**: Multiple markdown conflicts in one node cause parser breakdown
- **Garbled Output**: Text becomes corrupted ("Emall", "SERECT", "VHERE") when multiple rules conflict
- **Link Syntax Overload**: Traditional markdown link syntax `[text](url)` fails completely in complex combinations
- **@ Symbol Issues**: Email addresses cause "Unsupported" errors even with entity escaping in complex contexts

**Solutions - Combined Approach**:

1. **Apply ALL Validated Rules Systematically**:
   - ✅ Lists: `&minus;` for `-` at start of lines
   - ✅ Headers: Convert `# Header` to `**Header**` (headers don't render as bigger text)
   - ✅ Code: Use `<code>` tags instead of backticks to avoid delimiter conflicts
   - ✅ Special characters: Most work naturally, escape only problematic ones

2. **CRITICAL: Use HTML Anchor Tags for ALL Links/URLs/Emails**:
   - ❌ `admin@site.com` (causes parsing issues in complex contexts)
   - ✅ `<a href="mailto:admin@site.com">admin@site.com</a>` (works perfectly)
   - ❌ `https://api.example.com/v1` (causes "unsupported markdown" in combinations)
   - ✅ `<a href="https://api.example.com/v1">https://api.example.com/v1</a>` (renders correctly)
   - ❌ `[Documentation](http://docs.example.com)` (fails completely in complex nodes)
   - ✅ `<a href="http://docs.example.com">Documentation</a>` (works perfectly)

**Working Example**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    I["`Complex:
**Email**: <a href="mailto:admin@site.com">admin@site.com</a>
&minus; URL: <a href="https://api.example.com/v1">https://api.example.com/v1</a>
**Config**: wp-config.php
<code>SELECT * FROM users WHERE id = 1;</code>
Price: $29.99 (25% off!)
<a href="http://docs.example.com">Documentation</a>`"]
```

**Rule Summary**:
- **HTML Anchor Tags are MANDATORY**: For any URL, email, or link in Mermaid diagrams
- **Systematic Rule Application**: Apply ALL validated rules from Tests 1-8 together
- **No Markdown Link Syntax**: Never use `[text](url)` - always use `<a href="url">text</a>`
- **Email Protocol**: Use `<a href="mailto:email">email</a>` for email addresses
- **URL Protocol**: Use `<a href="url">url</a>` for web URLs
- **Complex Combinations Work**: When rules are applied systematically with HTML anchors

**CRITICAL RULE - HTML Anchor Tag Priority**:
**When displaying ANY link, URL, or email address in Mermaid diagrams:**
1. **PREFERRED**: Use HTML anchor tag syntax: `<a href="url">display text</a>`
2. **FALLBACK**: HTML entities approach from individual tests (for simple cases only)
3. **NEVER**: Use markdown link syntax `[text](url)` in complex nodes

**Failed Approaches**:
- ❌ Markdown link syntax in complex nodes: Causes complete parsing breakdown
- ❌ HTML entities for @ and : in complex contexts: Still causes "unsupported" errors
- ❌ Mixed approach: Inconsistent escaping leads to partial failures
- ❌ Over-escaping: Too many entities make text unreadable

## Failed Approaches

**@ Symbol**:
- ❌ `user\\@email.com` → Shows visible backslash
- ❌ `user&#64;email.com` → Shows `user&@email.com`
- ❌ `user\u0040email.com` → Shows literal Unicode
- ❌ `user-at-email.com` → Shows literal text instead of symbol
- ❌ Single quotes `'user@email.com'` → Parse error (LINK_ID)
- ❌ Parentheses `("user@email.com")` → Unsupported markdown error

**URLs with ://:**
- ❌ Content removal approach: `https direct url com` → Wrong solution (removes content)
- ❌ Backslash escaping: `https\\://example.com` → Shows visible backslashes
- ❌ URL encoding: `https%3A//example.com` → Shows literal encoding
- ✅ HTML entity solution: `&colon;` → Preserves exact URLs while preventing parsing errors

**Multi-line Combined Nodes**:
- ❌ `<br/>` tags with regular syntax → "Unsupported markdown: link" errors
- ✅ Markdown Strings with YAML frontmatter → Natural line breaks work correctly

### Test 10: URLs in Code Blocks ✅

**Problem**: URLs with `://` inside `<code>` blocks cause "Unsupported markdown: link" errors, even when using Markdown Strings with `htmlLabels: false`.

**Critical Discovery**: **URLs inside `<code>` blocks need BOTH colon AND forward slash escaping**

**Solutions**:

1. **Escape colons AND forward slashes in URLs within code blocks**:
   - ❌ `<code>http://localhost:5678</code>` → "Unsupported markdown: link" error
   - ❌ `<code>http&colon;//localhost&colon;5678</code>` → Still causes "Unsupported markdown: link" error
   - ✅ `<code>http&colon;&frasl;&frasl;localhost&colon;5678</code>` → Renders correctly

2. **Forward slash escaping**:
   - Use `&frasl;` HTML entity for forward slashes in URLs
   - Regular forward slashes in paths may work: `<code>/webhook</code>` (single slashes OK)
   - Double slashes in protocols need escaping: `//` → `&frasl;&frasl;`

3. **Double quotes in code blocks need escaping**:
   - ❌ `<code>{"key": "value"}</code>` → Parse error "got 'STR'"
   - ✅ `<code>{&quot;key&quot;: &quot;value&quot;}</code>` → Renders correctly

4. **Backslashes in code blocks should be avoided**:
   - ❌ `<code>curl -X POST url \</code>` → Parse error
   - ✅ `<code>curl -X POST url</code>` → Works (remove backslash)

**Working Example**:
```mermaid
---
config:
  flowchart:
    htmlLabels: false
---
graph TB
    URLCode["`**URLs in Code Blocks**
    <code>http&colon;&frasl;&frasl;localhost&colon;5678/webhook</code>
    <code>https&colon;&frasl;&frasl;api.example.com</code>`"]
    
    JSONCode["`**JSON in Code Blocks**
    <code>{&quot;event&quot;: &quot;test&quot;, &quot;data&quot;: {&quot;id&quot;: 123}}</code>`"]
    
    PathCode["`**Paths in Code Blocks**
    <code>/webhook</code>
    <code>/webhook-test</code>`"]
```

**Rule Summary**:
- **URLs in `<code>` blocks**: MUST use `&colon;` for colons AND `&frasl;` for forward slashes in protocol (`://`)
- **Single forward slashes**: May work without escaping (e.g., `/webhook`)
- **Double forward slashes**: MUST use `&frasl;&frasl;` (e.g., in `http://`)
- **Quotes in `<code>` blocks**: MUST use `&quot;` for double quotes
- **Backslashes**: Avoid line continuation backslashes in code blocks
- **This applies even with** `htmlLabels: false` and Markdown Strings syntax

**Key Insight**: 
The `<code>` tag doesn't create a "safe zone" for special characters. The Mermaid parser specifically triggers on URL patterns (`://`) even inside code blocks. Both colons and the double forward slashes in protocols must be escaped to prevent the parser from interpreting them as links.

## Testing Status

- ✅ Test 1: URLs and Links - COMPLETE
- ✅ Test 2: Markdown Formatting - COMPLETE  
- ✅ Test 3: Lists and Bullets - COMPLETE
- ✅ Test 4: Headers and Code - COMPLETE
- ✅ Test 5: Links and References - COMPLETE
- ✅ Test 6: File Paths - COMPLETE
- ✅ Test 7: Special Characters - COMPLETE
- ✅ Test 8: Tables and HTML - COMPLETE
- ✅ Test 9: Complex Combined - COMPLETE
- ✅ Test 10: URLs and Colons in Code Blocks - COMPLETE

**ALL TESTS COMPLETE ✅**

---

**Note**: Only rules that pass 100% rendering success without visible artifacts should be promoted to Claude.md.