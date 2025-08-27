# Test Fix 1 - JSON in Code Blocks

Testing the specific error that was occurring with JSON in code blocks.

## Original Problem Code

```mermaid
graph TB
    AUTH["`**Authentication Service**
    - OAuth2: https://auth.example.com/oauth2/token
    - SAML: https://auth.example.com/saml/sso
    * JWT expiry: 3600s
    + Refresh tokens enabled
    <code>{"token": "eyJhbGc...", "expires": 3600}</code>`"]
```

This should now work after our fix. The preprocessor should:
1. Find the `<code>` tags
2. Escape the double quotes to `&quot;`
3. Escape the URL colons to `&colon;`
4. Process list markers properly

## How to Test

Use the mcp-mermaid tool with this exact content and see if it renders without the 'STR' error.