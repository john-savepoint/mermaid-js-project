# Mermaid Markdown Testing in VS Code

## Test 1: URLs and Links (Unescaped)

```mermaid
graph TB
    A["URLs:<br/>https://example.com<br/>user@domain.com<br/>http://localhost:3000"]
```

## Test 1: URLs and Links (Escaped)

```mermaid
graph TB
    A["URLs:<br/>https\\://example\\.com<br/>user\\@domain\\.com<br/>http\\://localhost\\:3000"]
```

## Test 2: Formatting (Unescaped)

```mermaid
graph TB
    B["Formatting:<br/>**Bold text**<br/>*Italic text*<br/>~~Strikethrough~~<br/>_Underline_"]
```

## Test 2: Formatting (Escaped)

```mermaid
graph TB
    B["Formatting:<br/>\\*\\*Bold text\\*\\*<br/>\\*Italic text\\*<br/>\\~\\~Strikethrough\\~\\~<br/>\\_Underline\\_"]
```

## Test 3: Lists (Unescaped)

```mermaid
graph TB
    C["Lists:<br/>- First item<br/>* Second item<br/>+ Third item<br/>1. Numbered"]
```

## Test 3: Lists (Escaped)

```mermaid
graph TB
    C["Lists:<br/>\\- First item<br/>\\* Second item<br/>\\+ Third item<br/>1\\. Numbered"]
```

## Test 4: Headers and Code (Unescaped)

```mermaid
graph TB
    D["Headers:<br/># Header<br/>## Sub Header<br/>`code snippet`"]
```

## Test 4: Headers and Code (Escaped)

```mermaid
graph TB
    D["Headers:<br/>\\# Header<br/>\\#\\# Sub Header<br/>\\`code snippet\\`"]
```

## Test 5: Links (Unescaped)

```mermaid
graph TB
    E["Links:<br/>[Click here](https://example.com)<br/><https://auto.link.com>"]
```

## Test 5: Links (Escaped)

```mermaid
graph TB
    E["Links:<br/>\\[Click here\\]\\(https\\://example\\.com\\)<br/>\\<https\\://auto\\.link\\.com\\>"]
```