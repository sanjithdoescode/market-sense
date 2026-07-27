## 2024-05-18 - Unauthenticated Debug Route Exposed in Production
**Vulnerability:** The `/api/debug/demand` route was missing authentication and was accessible in production, allowing unauthorized users to trigger expensive external API calls (DoS and API quota exhaustion).
**Learning:** Even internal diagnostic or debug endpoints must be strictly protected, especially if they execute expensive backend logic. Furthermore, "debug" or "QA" routes should programmatically enforce environment checks rather than relying purely on comments or documentation.
**Prevention:** Always add authentication middleware (`requireAuth`) to debug endpoints, and explicitly block them in production using a middleware check (e.g. `process.env.NODE_ENV === 'production'`).

## 2024-07-27 - XSS Vulnerability in Markdown Parsing
**Vulnerability:** The Chat component (`client/src/pages/Chat.jsx`) used `dangerouslySetInnerHTML` to render markdown-parsed content directly into the DOM without sanitization, creating a potential Cross-Site Scripting (XSS) risk if malicious markdown payloads were returned by the AI or somehow injected into chat history.
**Learning:** Even when trusting an AI provider, parsed markdown should always be sanitized before being rendered with React's `dangerouslySetInnerHTML`, as markdown parsers do not inherently prevent malicious HTML or script tags from passing through.
**Prevention:** Always wrap raw HTML strings with `DOMPurify.sanitize()` before passing them into `dangerouslySetInnerHTML`.
