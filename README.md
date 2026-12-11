# Finometr for Claude Code

[Finometr](https://finometr.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin) shows small businesses, freelancers and households where their money is going, across several bank accounts, cash and several businesses at once, and warns before money runs short. It brings together bank accounts connected through finAPI (over 4,000 banks in Germany, Austria, France, Italy, Spain and the Netherlands via PSD2), accounts you keep by hand and imported statements, keeps units such as "Studio" and "Personal" apart, and forecasts each unit's balance from its planned payments. A unit can also have no accounts, for spending you share, such as a family budget or a trip: there Finometr shows what was spent and who paid how much.

This plugin connects Claude Code to your Finometr account. Ask about balances, transactions, the cash-flow forecast, spending by category, budgets, shared spending, projects and notifications in your own words, and get a daily brief. When you allow it, Claude can also create units and accounts you keep by hand, record transactions, plan one-off and recurring payments, import bank statements, set categories and notes, save the details you want kept on a transaction, keep a playbook for a unit or one of its projects, attach receipts and invoices to transactions, log hours on projects, set monthly targets, change the roles of people in your units and prepare an invitation that you send from the Finometr app. The skills have Claude say what it is about to write and wait for your yes, and Claude Code asks your permission before it calls a tool.

## What the Finometr tools cover

- **Units**: a unit keeps the accounts and transactions of one company or one family apart from the rest, with its own forecast; every Finometr user starts with one unit, Personal.
- **121 tools**: 42 that read and 79 that write, plus three prompts (`daily_briefing`, `get_started`, `weekly_review`). The write tools work only when you tick Write at sign-in.
- **Periods**: `search_transactions` and `set_category` take a period of up to 366 days. A longer one is clipped to its last 366 days, and the answer's note says so. Spending by category covers one calendar month, or any period up to a year with `from` and `to`; budget targets cover one calendar month per call; the cash-flow forecast looks 30, 60 or 90 days ahead.
- **Search totals**: a search with a text, category, account or amount filter gives the net, money out and money in over every matching row of the period in its summary, not only the page; without a filter it sums the page.
- **Custom categories**: on Pro and higher (the plan of the unit's owner), a unit can have custom categories inside the standard ones, for spending a standard category lumps together. Finometr's AI sorts new transactions into them by name and description. `set_category` moves earlier rows, up to 200 a call; with a dry run it only counts the rows a filter finds and shows a sample. A unit has up to 25 active custom categories on Pro and 50 on Team. Category names and descriptions go to Finometr's AI provider.
- **Removing and restoring**: removing is soft. Manual and planned transactions, manual accounts (with their rows, recurring payments and plans), empty projects, recurring payments, time entries, shared copies, people and companies (with their debts) and single debts can be removed and brought back: `list_removed_transactions`, `list_removed_accounts`, `list_removed_projects` and `list_removed_parties` list what can come back, and a `restore_*` tool brings each back. Custom categories are archived, not deleted. Bank transactions are never removed, and their amounts and texts stay as the bank reported them; their category, note, details, project and unit can change. Taking a person out of a unit has no restore: coming back takes a new invitation from the Finometr app.
- **Projects, hours and people**: projects with planned and actual income, costs and hours, time entries, and the people of your units with their roles (owner, admin, editor, viewer). Bank connections are made in the Finometr app. An invitation to a unit is prepared with `prepare_invite`; nothing is sent from the chat: you send it with the Send invitation button in the Finometr app.
- **Details and playbooks**: `set_data` keeps structured details you ask for on a transaction or a planned payment, such as the mileage and parts of a car service or the lines of a receipt, up to 8 KB. `search_transactions` finds rows by a key or a text in their details. The note stays your own text. A unit or a project can have a playbook: notes for assistants on how the records there are kept, up to 20,000 characters. An editor or higher writes it, and the unit's people are told that it changed, not what it says.
- **Units without accounts**: a unit can have no accounts, for spending you share, such as a family budget, a project or a trip. Its rows are moved or shared into it from other units (`move_transaction`, and `move_transactions` for up to 200 rows a call, with a dry run first). Such a unit has income and spending by period, no balance and no forecast. `get_unit_contributions` tells who paid how much over a period of up to 366 days.
- **People and debts**: the people and companies a unit lends to, borrows from or invests with (`list_parties`, `get_party`, `create_party`, `update_party`), their debts (`add_debt`, `update_debt`, `settle_debt`) and the transactions linked to them (`set_party`). `list_party_suggestions` gives Finometr's suggestions about a unit's transactions; `confirm_party_suggestion` accepts one after your yes, `undo_party_suggestion` puts it back within 24 hours, and `dismiss_party_suggestion` turns one down. A balance is what was recorded.
- **Alert levels**: Finometr warns when a unit's forecast goes below your alert level (0 unless you change it). `update_settings` sets a general level and a level for single units, shared units too. Each member of a shared unit is warned by their own level and channels.
- **Files**: `attach_file` saves a photo or PDF of a receipt or an invoice on a transaction, up to 5 a transaction and 10 MB each; `get_file` reads it again, up to 5 MB; `remove_file` deletes it for good.
- **Count in spending**: `set_counted` leaves a transaction, or every payment to one payee, future ones included, out of the spending or income figures, with a dry run to check the count and sum; balances and the forecast stay the same. `list_not_counted_payees` lists those payees.
- **Moves between your own accounts**: `list_transfer_hints`, `confirm_transfer_hint` and `reject_transfer_hint` for pairs of transactions that may be one move between your own accounts: the same amount out of one and into another a few days apart.
- **Where payments came from**: `get_cross_unit_payments` shows where one unit's payments were made from another unit's accounts. These are facts of where money moved, not debts.
- **Support**: `send_support_message` sends the Finometr team a message after you say yes to its full text, up to 5 a day.
- **Duplicates**: a statement import is a dry run by default, and rows already imported count as duplicates. A manual or planned transaction identical to a live one is not added twice unless you confirm a second one.

## What the tools can send, delete or change

Every tool below writes, so it works only when you tick Write at sign-in.

- **Send**: `send_support_message` sends a message to the Finometr team, only after you say yes to its full text. `send_financing_request` sends the Finometr team a financing request for a unit you own, and `withdraw_financing_request` takes it back. `request_email_code` sends a code to your own e-mail address, and `confirm_email` takes that code. No invitation is sent from the chat: `prepare_invite` only prepares one, and you send it in the Finometr app.
- **Delete or remove**: `delete_manual_transaction`, `delete_planned_transaction`, `delete_manual_account`, `delete_recurring_template`, `delete_project`, `delete_time_entry`, `delete_shared_copy`, `delete_party` and `delete_debt` remove softly, and a `restore_*` tool brings each back. `archive_category` archives a custom category and `restore_category` brings it back. Three things have no restore: `remove_file` deletes a file for good, and `remove_member` and `remove_from_team` take a person out, who then needs a new invitation. Bank transactions are never deleted.
- **Change access**: `set_member_role` changes a person's role in a unit. `remove_member` takes a person out of one unit and `remove_from_team` out of all your units. `revoke_invitation` cancels an invitation that was not accepted yet. `leave_unit` takes you out of a unit someone else shared with you.
- **Pay or move money**: nothing. Finometr does not send, hold or move money; tools such as `move_transaction` only file a record in another unit.
- **Publish**: nothing is made public. `get_export_link` and `get_invite_link` only give a link to you.

## What's new in 0.2.8

- Files on transactions: `attach_file` saves a photo or PDF of a receipt or an invoice (up to 5 a transaction, 10 MB each), `get_file` reads it again, up to 5 MB, `remove_file` deletes it for good.
- Count in spending: `set_counted` leaves a transaction, or every payment to one payee, future ones included, out of the spending or income figures, with a dry run to check the count and sum; balances and the forecast stay the same. `list_not_counted_payees` lists those payees.
- Moves between your own accounts: `list_transfer_hints`, `confirm_transfer_hint` and `reject_transfer_hint` for pairs of transactions that may be one move between your own accounts: the same amount out of one and into another a few days apart.
- `get_cross_unit_payments`: where one unit's payments were made from another unit's accounts. These are facts of where money moved, not debts.
- `send_support_message`: a message to the Finometr team after you say yes to its full text, up to 5 a day.
- Answers say pending card payments, how current the bank data is and when it updates next, what a bank account can spend, foreign-currency accounts in the unit's currency, and savings, investments and loans as their own sums, never as income or spending.
- `import_statement` can create the manual account (`newAccount`), and its dry run shows sample rows, totals, the period, near-duplicates and a check of the opening balance against the closing one.
- Category, project and details can be set on each imported or added row.

## What's inside

- **MCP server** `finometr` at `https://finometr.com/mcp`, the same server as the Finometr connector in the Claude connectors directory.
- **Skills**
  - `finometr-daily-brief`: the morning brief in one call.
  - `finometr-setup`: sets Finometr up with you. First what it needs (an account, transactions in it, a bank connection that works), then optional steps such as a unit of its own for your business, a monthly target or a custom category, each one to accept or skip. Say "Set up Finometr".
  - `finometr-import-statement`: reads a CSV, XLSX or PDF statement, previews the import with a dry run, then imports after you confirm.
- **Command** `/finometr:finometr-brief`: the daily brief.

## Install

Install Finometr from `/plugin` in Claude Code. Then run `/mcp`, pick `plugin:finometr:finometr` and sign in on the Finometr page that opens: check that it shows your account, tick Read, Write or both, and click Allow. With Read alone, the write tools are refused.

Without the plugin, you can add the server alone:

```bash
claude mcp add --transport http finometr https://finometr.com/mcp
```

Run it before starting Claude Code, or inside a running session prefixed with `!`, then restart the session, type `/mcp`, pick `finometr` and sign in.

## Your Finometr account

No Finometr account yet? Create one on the sign-in page that opens when you connect, or on [finometr.com](https://finometr.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin). Every new account starts with 30 days of Pro, no credit card required. The connection to an assistant is part of Pro and higher plans.

Sign-in uses OAuth 2.1 with PKCE on Finometr's own page; Claude never receives your Finometr password or your bank login. Each client gets its own connection (the Claude app and Claude Code are connected separately), and every connection is listed in Finometr under Settings → Connected assistants, where you can revoke it.

## What the plugin sends and where

The plugin has no code of its own: no scripts, hooks or local servers. It points Claude Code at `https://finometr.com/mcp`. When Claude uses a Finometr tool, the request goes to that server, and what the tool returns goes to Claude under your agreement with Anthropic. What Finometr stores about the connection, and for how long, is in the [Privacy Policy](https://finometr.com/privacy?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin), section "Connecting an AI assistant".

## Links

- Finometr: https://finometr.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin
- Connecting an AI assistant: https://finometr.com/docs/assistants?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin
- Privacy Policy: https://finometr.com/privacy?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin
- Terms of Service: https://finometr.com/terms?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin
- Support: https://finometr.com/support?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin (or support@finometr.com)

## License

MIT, see [LICENSE](LICENSE).
