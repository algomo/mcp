# Algomo

Set up and run [Algomo](https://www.algomo.com)'s AI customer service and sales agent from Claude.

Algomo runs an AI agent on your website that answers visitors, captures leads and books meetings. This plugin connects Claude to the Algomo server at `https://mcp.algomo.com/mcp` and adds a skill on how to use it. You sign in with your Algomo account over OAuth, and the connection acts with the permissions your account has in that workspace. The plugin runs no code on your machine.

## What Claude can do

- read your workspace: chatbots, workflows, custom agents, cards, knowledge-base pages, connectors, conversations and past workflow runs
- create, change and delete configuration: knowledge, greetings, workflows, integrations and the website messenger. These changes are staged in an edit session and go live when the session is published.
- change messenger options, tasks and onboarding answers, which take effect immediately
- publish an edit session, making its changes live, or discard it, and write data table rows live
- run workflows and custom agents, which may send emails or messages as the workflow defines, send test messages to a chatbot and run its test cases
- with the optional Algomo browser extension, test your own website: on the websites listed in your Algomo workspace, and only in tabs you turned the extension on for, it loads pages, runs scripts in them and sends requests to the site as your signed-in browser. It does nothing on any other site.

## Tools

| Tool | What it does |
|---|---|
| `algomo_read` | Reads your workspace. |
| `algomo_edit` | Creates, changes and deletes configuration in an edit session, and changes messenger options, tasks and onboarding answers directly. |
| `algomo_publish` | Makes a session's changes live, or discards them, and writes data table rows live. Claude asks you first. |
| `algomo_run` | Runs workflows, custom agents, test replies and test cases, and tests your website through the browser extension, only on the websites listed in your workspace. Claude asks you first. |

## Privacy and support

- Guide: https://www.algomo.com/docs/mcp/connect
- Privacy policy: https://www.algomo.com/privacy-policy
- Support: https://www.algomo.com/contact-us
