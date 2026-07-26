## 2024-05-18 - Unauthenticated Debug Route Exposed in Production
**Vulnerability:** The `/api/debug/demand` route was missing authentication and was accessible in production, allowing unauthorized users to trigger expensive external API calls (DoS and API quota exhaustion).
**Learning:** Even internal diagnostic or debug endpoints must be strictly protected, especially if they execute expensive backend logic. Furthermore, "debug" or "QA" routes should programmatically enforce environment checks rather than relying purely on comments or documentation.
**Prevention:** Always add authentication middleware (`requireAuth`) to debug endpoints, and explicitly block them in production using a middleware check (e.g. `process.env.NODE_ENV === 'production'`).
## 2024-05-19 - XSS Vulnerability in Markdown Parsing
**Vulnerability:** A High-priority Cross-Site Scripting (XSS) vulnerability was found in `client/src/pages/Chat.jsx`. Markdown text parsed to HTML was being injected into the DOM via `dangerouslySetInnerHTML` without sanitization.
**Learning:** Never trust input from external sources or parsing functions when injecting HTML. While `parseMarkdownToHtml` might do some encoding, it's not a substitute for a dedicated sanitizer.
**Prevention:** Always use a robust HTML sanitizer like `DOMPurify` before passing data to `dangerouslySetInnerHTML`.
