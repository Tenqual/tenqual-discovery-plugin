---
name: alert-management
description: Draft, estimate, create, update, activate, or deactivate Tenqual tender alerts with clear activation language.
---

Use this skill when the user wants to create, draft, estimate, update, enable, disable, activate, or manage a Tenqual tender alert.

## Activation Language

Avoid the label "Create paused" because it is ambiguous.

Use these labels instead:

- "Create inactive for review": save the alert definition without activating matching or delivery yet.
- "Activate immediately": create the alert as active so it can start matching and delivering according to its configured delivery settings.

Explain inactive alerts as:

"The alert is saved in Tenqual, but it is not active yet. You can review and edit the setup before activating it later."

## Procedure

1. Use `tenqual_draft_alert` when the user gives a natural-language business description and wants Tenqual to suggest alert criteria.
2. Poll `tenqual_get_alert_draft` until ready. Let the user review the criteria, markets and treatment of uncertain notices. Use `tenqual_preview_alert_draft` to inspect real examples. Reuse its draft ID when polling. The legacy keyword estimate is only a comparison and cannot predict daily workload.
3. Explain the selected email, API and webhook destinations. Ask whether to save inactive or activate immediately. A webhook needs an active endpoint subscribed to that alert. Daily pull also needs the API feed.
4. Prefer `tenqual_save_alert_draft` with the approved draft ID to retain semantic queries. Use one stable request key per operation, including retries. The default is inactive with API only. Confirm external delivery before enabling. For edits, supply the original alert ID and expected version. Omit channel settings to keep them or supply all three to replace them.
5. For explicit definitions or older servers, `tenqual_create_alert` defaults to active. Set `enabled=false` for inactive creation. An omitted email list on active create uses the verified creator. Pass `email_recipients=[]` for no email. Confirm delivery before setting `confirm_external_delivery`. Use `tenqual_update_alert` with the current version for existing alerts.
6. Use `tenqual_list_opportunities` for one tender with all relevant alert matches. Preserve each match ID and reason, including document changes. Save each feed cursor separately. Use `tenqual_list_delivery_events` for existing individual event consumers.

## Safety

Tenqual is a discovery service. Do not claim that alerts submit bids, contact buyers, or make procurement decisions.
