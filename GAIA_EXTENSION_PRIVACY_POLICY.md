# Privacy Policy — GAIA Lens

**Last updated:** April 26, 2026

**Contact:** contact@smarthelio.com · **Publisher:** SmartHelio

This policy describes how the **GAIA Lens** Chrome extension (“the Extension”) handles information. The Extension is built for solar performance analysis workflows (e.g. dashboards and monitoring tools). It does not sell your data.

## What the Extension does

GAIA Lens adds an on-page chat that sends **context from the tab you are on**, plus **your questions**, to an **HTTP(S) endpoint that you configure** in the Extension’s options (your own or your organization’s AI/backend server). The Extension does not send this content to the developer’s servers unless you point the Extension at those servers yourself.

## Information that may be processed

When you use the chat or screenshot flow, the Extension may collect and transmit:

- **Page metadata:** title and URL of the active tab.
- **Visible text** extracted from the page (and, where the browser allows, text inside same-origin embedded frames).
- **Visual context:** encoded snapshots of large charts/images and canvas/SVG content detected on the page (subject to size limits in the Extension), or a **region you select** in screenshot mode, sometimes with a short text note you type.
- **Your messages:** the questions or instructions you enter in the chat or screenshot note field.
- **Session fields** your backend returns (for example a thread identifier), stored in the Extension only to continue a conversation if your backend uses that pattern.

The Extension **does not** run unrelated advertising analytics in the code shipped with this project. Processing of data **after** it reaches your configured server is governed by **that server’s** privacy practices and your agreement with its operator.

## Data stored on your device

The Extension uses **Chrome’s local storage** to save:

- Your configured **backend URL** and optional **API key** (or similar header value you provide).
- **UI preferences** (for example chat panel size).

This data stays on your device unless you use sync features of the browser that replicate extension storage (if applicable). You can clear Extension data via Chrome’s extension settings.

## Permissions (why they are needed)

- **`storage`:** save your backend URL, optional key, and UI settings.
- **`tabs` / `activeTab`:** know which tab to capture and send tab URL where needed.
- **`scripting`:** inject the user interface and capture helpers into pages you use.
- **Broad host access (`<all_urls>`):** lets the Extension run on the dashboards and sites where you choose to use it. The Extension only acts when you use its features; it does not silently upload all browsing activity.

## Your choices and responsibilities

- You choose **which backend URL** to use. You should use HTTPS and a provider you trust when handling operational or personal data.
- If you are using GAIA Lens as part of work, follow your employer’s data-handling and AI-use policies.

## Children’s privacy

The Extension is not directed at children under 13, and we do not knowingly collect personal information from children.

## Changes

We may update this policy when the Extension changes. The “Last updated” date will be revised. Continued use after changes means you accept the updated policy.



---

*This document is provided for transparency and store compliance. It is not legal advice; have counsel review it if you need a binding policy for your organization.*
