\*\*\*\*# Comprehensive Mermaid Escaping Test

Testing ALL escaping rules in Markdown format for VS Code validation.

## Test 1: URLs and Links

### Unescaped (Should this fail?)

```mermaid
graph TB
    A["URLs:<br/>https://example.com<br/>user@domain.com<br/>http://localhost:3000"]
    B["https://direct.url.com"]
    C["user@email.com"]
    D["http://localhost:8080"]
    E["ftp://files.example.org"]
```

### Fixed Version (Working Solution)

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

## Test 2: Markdown Formatting

### Unescaped (Should this fail?)

```mermaid
graph TB
    B["Formatting:<br/>**Bold text**<br/>*Italic text*<br/>~~Strikethrough~~<br/>_Underline_"]
    C["**Bold start"]
    D["*Italic start"]
    E["~~Strike start"]
    F["_Underline start"]
    G["__Double underline start"]
```

### Fixed Version (Markdown Strings Solution)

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

## Test 3: Lists and Bullets

### Unescaped (Should this fail?)

```mermaid
graph TB
    C["Lists:<br/>- First item<br/>* Second item<br/>+ Third item<br/>1. Numbered"]
    D["- Dash start"]
    E["* Asterisk start"]
    F["+ Plus start"]
    G["1. Number start"]
    H["2. Second number"]
```

### Fixed Version (Working Solution)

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

## Test 4: Headers and Code

### Unescaped (Should this fail?)

````mermaid
graph TB
    D["Headers:<br/># Header<br/>## Sub Header<br/>`code snippet`"]
    I["# Header start"]
    J["## Sub header start"]
    K["### Triple header start"]
    L["`code start"]
    M["```block start"]
````

### Fixed Version (Working Solution)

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

## Test 5: Links and References

### Unescaped (Should this fail?)

```mermaid
graph TB
    E["Links:<br/>[Click here](https://example.com)<br/><https://auto.link.com>"]
    N["[Link start](https://example.com)"]
    O["<https://autolink.start>"]
    P["[Reference link][ref1]"]
    Q["![Image link](image.png)"]
```

### Fixed Version (Working Solution)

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

## Test 6: File Paths

### Unescaped (Should this fail?)

```mermaid
graph TB
    F["Paths:<br/>/var/www/html<br/>C:\\Program Files\\<br/>wp-config.php"]
    R["/var/www/html/index.php"]
    S["C:\\Program Files\\App\\config.json"]
    T["~/Documents/project.txt"]
    U["./relative/path/file.js"]
    V["../parent/directory/file.md"]
```

### Fixed Version (Markdown Strings Solution)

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
    S["`C:\\Program Files\\App\\config.json`"]
    T["`~/Documents/project.txt`"]
    U["`./relative/path/file.js`"]
    V["`../parent/directory/file.md`"]
```

## Test 7: Special Characters

### Unescaped (Should this fail?)

```mermaid
graph TB
    G[Special:<br/>Price: $29.99<br/>Progress: 85%<br/>Math: 2 + 2 = 4]
    W[$Price start]
    X[%Progress start]
    Y[&Ampersand start]
    Z[!Exclamation start]
    AA[?Question start]
    BB[:Colon start]
```

### Fixed Version (Regular Syntax - No YAML)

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

### Fixed Version (Markdown Strings - With YAML)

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

## Test 8: Tables and HTML

### Unescaped (Should this fail?)

```mermaid
graph TB
    H[Tables:<br/>Name | Age<br/><div>content</div><br/>> Blockquote]
    CC[|Table start]
    DD[<div>HTML start]
    EE[>Blockquote start]
    FF[<script>Script start]
    GG[<!--Comment start]
    HH[| Name | Age | Status |]
    II[<div class="content">Styled content</div>]
    JJ[> This is a blockquote with content]
```

### Fixed Version (Regular Syntax - No YAML)

```mermaid
graph TB
    H["Tables:<br/>Name &verbar; Age<br/>&lt;div&gt;content&lt;/div&gt;<br/>&lt;blockquote&gt;Blockquote&lt;/blockquote&gt;"]
    CC["&verbar;Table start"]
    DD["&lt;div&gt;HTML start"]
    EE["&lt;blockquote&gt;Blockquote start&lt;/blockquote&gt;"]
    FF["&lt;script&gt;Script start"]
    GG["&lt;!--Comment start"]
    HH["&verbar; Name &verbar; Age &verbar; Status &verbar;"]
    II["&lt;div class=&quot;content&quot;&gt;Styled content&lt;/div&gt;"]
    JJ["&lt;blockquote&gt;This is a blockquote with content&lt;/blockquote&gt;"]
```

### Fixed Version (Markdown Strings - With YAML)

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
    EE["`<blockquote>Blockquote start</blockquote>`"]
    FF["`&lt;script&gt;Script start`"]
    GG["`&lt;!--Comment start`"]
    HH["`&verbar; Name &verbar; Age &verbar; Status &verbar;`"]
    II["`<div class=&quot;content&quot;>Styled content</div>`"]
    JJ["`<blockquote>This is a blockquote with content</blockquote>`"]
```

## Test 9: Complex Combined

### Unescaped (Should this fail?)

```mermaid
graph TB
    I["Complex:<br/>**Email**: admin@site.com<br/>- URL: https://api.example.com/v1<br/># Config: wp-config.php<br/>`SELECT * FROM users WHERE id = 1;`<br/>Price: $29.99 (25% off!)<br/>[Documentation](http://docs.example.com)"]
    HH["**Bold start with email@domain.com"]
    II["- List with https://url.com"]
    JJ["# Header with `code` inside"]
    KK["`SQL: SELECT * FROM table;`"]
    LL["[Link](https://example.com) with $price"]
    MM["|Table| with <tag> and >quote"]
```

### Fixed Version (Markdown Strings Solution)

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
<a href="http&colon;//docs.example.com">Documentation</a>`"]
    HH["`**Bold start with email&commat;domain.com**`"]
    II["`&minus; List with https&colon;//url.com`"]
    JJ["`**Header with** <code>code</code> **inside**`"]
    KK["`<code>SQL: SELECT * FROM table;</code>`"]
    LL["`[Link]&lpar;https&colon;//example.com&rpar; with $price`"]
    MM["`&verbar;Table&verbar; with &lt;tag&gt; and <blockquote>quote</blockquote>`"]
```

## Testing Notes

Based on HTML test results:

- **Working unescaped**: URLs, Bold/Italic, Lists, File paths, Special characters
- **Problem areas**: Strikethrough (`~~`), Complex links (`[]()`), Code blocks (`` ` ``)
- **Escaping issues**: Visible backslashes appearing in output

## Expected VS Code Results

This markdown file should be tested in VS Code with Mermaid extensions to see:

1. Which unescaped versions actually render correctly
2. Which escaped versions show visible backslashes (indicating over-escaping)
3. Which elements genuinely need escaping vs. work fine as-is
4. Differences between HTML rendering and VS Code markdown preview

The goal is to identify the minimal set of characters that actually need escaping without creating visible artifacts.
