# Pinseeker GHL n8n Automation

Continuation of the Pinseeker Golf automation work from `custom-booking-flow-square-api`.

This repository stores n8n workflow exports for syncing customer, lead, booking, and inquiry data across GoHighLevel (GHL), Twenty CRM, Square, and USchedule-related imports.

## Tags

`ghl` `n8n` `automation` `square-api` `twenty-crm` `pinseeker-golf`

## Workflows

- `USchedule Import.json` - Form-triggered CSV/file import workflow that extracts records, searches Twenty CRM people, then creates or updates matching records.
- `Square Sync.json` - Webhook workflow for Square events. It searches Twenty CRM by phone/email and creates or updates people records.
- `Twenty -_ GHL sync.json` - Scheduled sync from Twenty CRM to GHL. It paginates people from Twenty, prepares payloads, and posts contacts into LeadConnector/GHL.
- `GHL Sync.json` - GHL webhook router that sends event inquiries, league inquiries, and employment applications into Twenty CRM people records.

## System Overview

The automation layer connects the operational tools used by Pinseeker Golf:

- **Twenty CRM** acts as the central customer and lead database.
- **GHL / LeadConnector** receives synced contact records and sends inquiry webhooks.
- **Square** sends payment/customer events into the CRM flow.
- **USchedule imports** provide batch contact or booking-related records.
- **n8n** coordinates webhook intake, data normalization, matching, create/update logic, and scheduled sync jobs.

## Notes

- Workflow credentials are referenced by n8n and are not stored as usable secrets in this repo.
- Import these JSON files into n8n before editing or deploying.
- Review endpoint URLs and credential mappings for the target Pinseeker environment before activating workflows.
