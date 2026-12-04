# CoreHub — Intake & Order Orchestration Pipeline

Live Endpoint: **https://solis88consulting.github.io/corehub/**

## Overview
An end-to-end operational pipeline built by **Solis 88 Consulting** connecting front-end traffic attribution with deterministic back-end workflow automation.

## Architecture Flow
1. **Front-End Attribution (`index.html`):** Captures `?source=` query parameters on page load, fires analytics events, and injects attribution metadata into the embedded Tally intake form.
2. **Webhook Ingestion (n8n):** Receives structured `POST` payloads upon submission.
3. **Structured Data Logging (Google Sheets):** Appends session/lead tracking and pending order records across dedicated operational sheets.
4. **Automated Fulfillment Comms (Gmail):** Sends immediate, parameterized order confirmation receipts to customers.
