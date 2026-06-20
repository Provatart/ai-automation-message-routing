# Deployment Log

## Project

Project 002 — Message Routing with n8n

---

## Objective

Build a workflow that receives user requests through an n8n form and routes messages to different communication channels.

---

## Environment

- VPS
- Docker
- Self-hosted n8n
- Mattermost
- Telegram Bot API
- HTTPS access

---

## Step 1 — Create Form Trigger

Created an n8n Form Trigger node.

Form fields:

- Name
- Phone
- Destination Channel
- Question

Destination Channel implemented using Radio Buttons:

- Telegram
- Mattermost

---

## Step 2 — Process Form Data

Verified incoming JSON payload.

Example:

```json
{
  "Ваше имя:": "Anton",
  "Телефон:": "79123333333",
  "Куда направить сообщение:": "Telegram",
  "Вопрос:": "Test message"
}
```

Confirmed successful data extraction using expressions.

---

## Step 3 — Configure Conditional Routing

Added IF node.

Condition:

```javascript
{
  {
    $json["Куда направить сообщение:"];
  }
}
```

Equals:

```text
Telegram
```

Workflow branches:

- True → Telegram
- False → Mattermost

---

## Step 4 — Configure Telegram Delivery

Configured Telegram Bot credentials.

Implemented message template using dynamic expressions.

Successfully delivered test messages to Telegram chat.

---

## Step 5 — Configure Mattermost Delivery

Created Incoming Webhook in Mattermost.

Configured HTTP Request node.

Method:

```text
POST
```

Body Type:

```text
JSON
```

Payload:

```json
{
  "text": "Message content"
}
```

Verified successful delivery to Mattermost channel.

---

## Step 6 — Configure User Feedback

Added Form Ending nodes.

Implemented dynamic completion messages.

Telegram branch:

```text
Thank you, <name>.
Your request has been delivered to Telegram.
```

Mattermost branch:

```text
Thank you, <name>.
Your request has been delivered to Mattermost.
```

---

## Final Result

Workflow successfully performs:

- Form submission
- JSON processing
- Conditional routing
- Telegram integration
- Mattermost integration
- Dynamic user feedback

Project completed successfully.
