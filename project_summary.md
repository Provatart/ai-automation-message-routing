# Project Summary

## Overview

This project demonstrates a simple message routing workflow built with self-hosted n8n.

A user submits a form, selects a destination channel, and the workflow automatically routes the message to either Telegram or Mattermost.

The project was created as part of a practical learning path focused on automation, webhooks, API integrations, and workflow orchestration.

---

## Key Features

- Self-hosted n8n deployment
- Dynamic web form
- JSON data processing
- Conditional routing with IF node
- Telegram Bot API integration
- Mattermost Incoming Webhook integration
- Personalized completion messages
- HTTPS-enabled access

---

## Workflow

```text
User Form
    │
    ▼
 Form Trigger
    │
    ▼
    IF
 ┌──┴──┐
 ▼     ▼
Telegram Mattermost
 └──┬──┘
    ▼
Form Ending
```

---

## Live Demo

Try the workflow here:

https://n8n.provatart.ru/form/3640d822-baf6-4e16-8e79-42fdb8fd1fa9

---

## Technologies

- n8n
- Docker
- Nginx
- Telegram Bot API
- Mattermost Webhooks
- JSON
- HTTPS

---

## Skills Demonstrated

- Workflow Automation
- API Integration
- Webhooks
- Conditional Logic
- Self-Hosted Infrastructure
- Docker-based Deployment
- Business Process Automation
