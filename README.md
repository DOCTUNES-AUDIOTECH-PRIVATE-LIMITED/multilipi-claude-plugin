# MultiLipi Plugin for Claude

Connect your MultiLipi dashboard to Claude to manage website translation projects, configure target languages, protect brand vocabulary with custom glossary rules, exclude sensitive URLs, monitor real-time word credit consumption, and inspect multilingual SEO & GEO (Generative Engine Optimization) analytics.

## Features

- **Project & Workspace Management:** List translation projects, view project settings, switch workspaces, and check live word/page-view credit balances.
- **Website Onboarding & Setup:** Onboard new domains, select plans and target languages, and verify DNS or script integration.
- **Linguistic Assets:** View, add, update, and delete Glossary terms and Translation Memory (TM) pairs.
- **Translation Exclusions:** Manage URL regex exclusion rules and HTML/CSS block exclusions.
- **Multilingual SEO & GEO Analytics:** Inspect translation requests, word consumption, page views, and AI crawler analytics.

## Data & Privacy

- **Remote MCP Server:** Connects over HTTPS (Streamable HTTP) to `https://dashboard-mcp.multilipi.com/mcp`.
- **Authentication:** Uses OAuth 2.1 with PKCE (`https://dashboard.multilipi.com`). No passwords or API keys are stored in the plugin.
- **Data Sent:** Only the parameters required for the MultiLipi tool you invoke (such as domain IDs, language codes, glossary terms, or exclusion rules) are sent to MultiLipi's API on your behalf.
- **Privacy Policy:** https://multilipi.com/privacy_policy
- **Terms of Service:** https://multilipi.com/terms_and_conditions
- **Support:** https://multilipi.com/contact-us
