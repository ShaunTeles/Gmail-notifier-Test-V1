# Gmail Watchdog → Telegram Notifier

An n8n workflow that watches your Gmail inbox for emails from `info@knihobot.cz` with **"Watchdog"** in the subject line, and fires a Telegram notification instantly.

## Trigger Criteria
| Field | Value |
|-------|-------|
| From | `info@knihobot.cz` |
| Subject contains | `Watchdog` |
| Read status | Unread only |
| Poll frequency | Every minute |

## Telegram Message Format
```
📬 Watchdog Alert!

From: info@knihobot.cz
Subject: Watchdog - [email subject]
Date: [date received]

[email snippet/preview]
```

## Setup in n8n
1. Import `workflow.json` via **Workflows → Import from file**
2. Open the **Gmail Trigger** node → connect your Gmail OAuth2 credential
3. Open the **Send Telegram Message** node → connect your Telegram credential and set your **Chat ID**
4. Activate the workflow
