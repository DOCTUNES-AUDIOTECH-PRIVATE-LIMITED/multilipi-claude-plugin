# MultiLipi Plugin for Claude

Manage your multilingual website by asking Claude. This plugin connects Claude to your MultiLipi account, so you can add languages, protect brand terms, exclude pages from translation, and check usage and traffic without opening the dashboard.

MultiLipi translates websites into 120+ languages and prepares the translated pages for two kinds of search:

- **Multilingual SEO** helps people find your pages on search engines in their own language.
- **GEO (Generative Engine Optimization)** helps AI assistants such as ChatGPT, Gemini, and Perplexity understand and cite your pages.

The plugin is for website owners, marketing and SEO teams, online stores, and agencies that look after several client sites.

## What you can do

- **Projects:** List your translation projects, review their settings, and switch workspaces.
- **New websites:** Add a domain, choose its languages, and check that its DNS or script setup works.
- **Brand terms:** View, add, update, and delete glossary terms and translation memory pairs.
- **Exclusions:** Keep chosen URLs or page sections out of translation.
- **Usage:** Check your remaining translated words and page views.
- **Analytics:** Review translation requests, page views, and visits from AI crawlers.

## Example prompts

- "Show my MultiLipi projects and the languages each one uses."
- "How many translated words do I have left this month?"
- "Add our brand name to the glossary so it is never translated."
- "Stop translating every page under `/checkout`. Show me the rule before you save it."
- "Which AI crawlers visited my site in the last 30 days?"
- "Help me set up translation for a new website in Spanish and German."

## Before you start

You need a MultiLipi account on a plan that includes the MCP Server feature (Business / Growth plan and above, or AppSumo Tier 4+). See [plans and pricing](https://multilipi.com/pricing).

## Set up

1. Add the **MultiLipi** plugin to Claude from the plugin directory.
2. When Claude asks you to connect MultiLipi, sign in at [dashboard.multilipi.com](https://dashboard.multilipi.com) in your browser.
3. Review the access requested and approve it. There is no API key to create or paste.
4. Return to Claude and ask: `"Show my MultiLipi projects."`

If your projects appear, you are connected.

## Changes to your live website

Some requests only read information. Others change your MultiLipi settings and can affect your live site, such as adding a language, editing a glossary term, or deleting an exclusion rule. Ask Claude to show you a change before it saves, and review each tool request before you approve it.

## Data and privacy

- **Connection:** The plugin connects over HTTPS to one remote server, `https://dashboard-mcp.multilipi.com/mcp`. It runs no local code.
- **Sign-in:** OAuth 2.1 with PKCE through `https://dashboard.multilipi.com`. The plugin stores no passwords or API keys.
- **What is sent:** The details needed for the action you ask for, such as a domain, language code, glossary term, or exclusion rule.
- **What MultiLipi processes:** When a page is translated, its text goes to MultiLipi and its translation provider. The original and translated text may be stored to speed up delivery.
- **Retention:** Translation content, glossary terms, and translation memory are normally kept for the life of the project or account. Service logs are normally kept for up to 12 months.
- **Model training:** MultiLipi does not use your content to train general models unless you opt in.

Do not include passwords, payment details, or other sensitive data in your requests. Read the full [Privacy Policy](https://www.multilipi.com/privacy_policy) and [Terms of Service](https://www.multilipi.com/terms_and_conditions). For privacy questions, email `privacy@multilipi.com`.

## Troubleshooting

- **The sign-in window does not open:** Allow pop-ups for Claude, then connect again.
- **Sign-in did not finish:** Your dashboard session may have expired. Sign in to the dashboard, then reconnect.
- **Connected, but no MultiLipi tools appear:** Disconnect and reconnect MultiLipi, then start a new chat.
- **A project is missing:** Check that you signed in to the right MultiLipi account and workspace.
- **An action is refused:** Check that your plan includes the feature and that you approved the access it needs.
- **You used the older `npx` setup:** Remove it. It has been replaced by the hosted connection in this plugin.

## Help and resources

- **Support:** [multilipi.com/contact-us](https://multilipi.com/contact-us) or email `support@multilipi.com`
- **Website:** [multilipi.com](https://multilipi.com)
- **Privacy Policy:** [multilipi.com/privacy_policy](https://www.multilipi.com/privacy_policy)
- **Terms of Service:** [multilipi.com/terms_and_conditions](https://www.multilipi.com/terms_and_conditions)
