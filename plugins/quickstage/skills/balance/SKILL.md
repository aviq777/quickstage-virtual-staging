---
name: balance
description: Show the staging credits and QuickFix balance for the QuickStage email connected to Claude Code.
disable-model-invocation: true
allowed-tools: mcp__plugin_quickstage_quickstage__get_account_status
---

Call the QuickStage `get_account_status` tool once and report, in two or three short lines:

- the connected QuickStage email (`email`)
- staging credits available here (`available_staging_allowance`) and that each photo uses `cost_per_photo` staging credits
- the separate QuickFix balance (`quickfix_balance`)
- the returned `message`, word for word

If `eligible` is false, add the returned `account_access_url` as QuickStage access information, not as a purchase or upgrade link. Don't mention prices, free photos or plans unless the response states them. Don't start staging or any other tool call.

If the server answers that sign-in is needed, say the QuickStage connection isn't signed in and tell the user to run `/mcp`, choose the QuickStage server and authenticate with their QuickStage email. If the tool fails for any other reason (the service is unavailable, or the tool is turned off), say the balance could not be checked right now and do not send them to sign in again. A failed check means the balance is unknown, not zero. Never ask for codes or passwords in chat.
