---
name: monthly-service-review
description: Automates the monthly ACMC/MSIO Service Review prep workflow for enterprise customers (e.g. Samsung SIEL) — duplicating and renaming last month's Service Review deck on SharePoint, sharing edit rights with prep-call attendees, and filling in the "MSIO - ACMC Service Review Form" wiki page (IMS Org ID, Primary EO, contract type, prep/review dates, deck link). Trigger this whenever the user mentions "service review", "monthly service review", "ACMC review", "SIEL review", the MSIO wiki form, or asks to run this process for all customers, for a specific named customer, or around the 14th of the month. Also trigger if the user asks to add a new customer to this recurring review process.
---

# Monthly Service Review Automation

This skill runs a recurring, per-customer workflow on/around the **14th of every month**. The full worked example for **Samsung SIEL** is in `references/customers.md` — treat every other customer the same way, substituting that customer's row from the table.

If the user says "do it for all customers," loop over every row in `references/customers.md` and run the full workflow below for each one, reporting results per customer at the end (don't silently skip failures — call them out).

If a customer the user names isn't in `references/customers.md` yet, ask them for the fields in that table (see "Adding a new customer" below) before running the workflow for that customer, then add the row so future runs don't need to ask again.

## Required tools

Load these via `tool_search` before starting (don't guess parameter names — search first):
- **Microsoft 365** tools — `sharepoint_search` / `sharepoint_folder_search` (find the Service Review folder and the latest deck), `outlook_calendar_search` (find the prep call and the monthly service review meeting)
- **Slack** tools — `slack_send_message` and a way to read the reply (e.g. `slack_read_thread` / `slack_read_channel`) to ask Agent @Aura for IMS Org ID + Primary EO
- **adobe-wiki** tools — `get_wiki_content`, `update_wiki_content` (and `search_wiki_content` if you need to relocate the form page) to fill in the MSIO - ACMC Service Review Form

## Workflow (run once per customer)

### 1. Locate the deck and duplicate it
- Open the customer's SharePoint Service Review folder (`sharepoint_url` column in the customer table).
- Find the most recently created/modified Service Review deck in that folder.
- Duplicate it into the same folder, renaming the copy by swapping the previous month/year for the current one — keep the rest of the filename identical. E.g. `SIEL ACMC Enhanced Service Review July'26` → `SIEL ACMC Enhanced Service Review August'26`.
- **Caveat:** the loaded Microsoft 365 tools are search/read-oriented. If no tool call actually performs a server-side copy+rename, don't fabricate success — tell the user you found the source file and give them the direct link, and ask them to duplicate/rename it (or do it yourself if you have file-writing tool access, e.g. via a connected SharePoint/OneDrive MCP).

### 2. Get the edit-rights link and share it with prep-call attendees
- Get the new deck's "anyone with the link can edit" (or org edit-access) URL.
- Find this month's prep call for the customer via `outlook_calendar_search`, searching for the customer's `prep_call_search_term` (e.g. "SIEL prep").
- Pull the attendee list from that meeting and share the edit URL with them (reply-all on the invite, a Teams/Outlook message, or however the user prefers — ask if unclear the first time, then remember their preference).
- Keep this URL — it's needed again in step 4.

### 3. Open the MSIO - ACMC Service Review Form wiki page
- Page: https://wiki.corp.adobe.com/spaces/neolane/pages/2924461014/MSIO+-+ACMC+Service+Review+Form
- Use the adobe-wiki tools to read its current structure/format before editing, so the new entry matches the existing formatting.

### 4. Gather the field values, then fill in the wiki
For the customer:
- **IMS Org ID** and **Primary EO**: message Agent @Aura in Slack channel https://adobe.enterprise.slack.com/archives/C0B15HS3N80, asking for these for the customer by name. If the customer table has a `sample_jira` reference, you can also cross-check/derive the IMS Org ID from past JIRAs raised for that customer if Aura is slow or unavailable.
- **Contract type**: always "Enterprise" — this is fixed, don't ask.
- **Description**: paste the edit-rights deck URL from step 2.
- **Prep date**: the date/time of the customer's prep call meeting found in step 2's calendar search.
- **Service review date**: the date/time of this month's monthly service review meeting for the customer, found via `outlook_calendar_search` using the customer's `review_call_search_term`.
- Enter all of the above as a new row/entry in the wiki form via `update_wiki_content`.

### 5. Confirm
Summarize what was done for the customer: deck duplicated (or link to duplicate manually), who the edit link was shared with, and the wiki entry that was added — including the IMS Org ID and Primary EO you got from Aura, so the user can sanity-check them.

## Adding a new customer

To extend this skill to a new customer, get these fields and append a row to `references/customers.md`:

| Field | Description | Example (Samsung SIEL) |
|---|---|---|
| `customer_name` | Name used in deck titles, wiki entries, Slack asks | Samsung SIEL |
| `sharepoint_url` | Direct link to that customer's Service Review folder | (see reference file) |
| `deck_name_pattern` | Deck filename pattern, with `{month}` as placeholder | `SIEL ACMC Enhanced Service Review {month}` |
| `prep_call_search_term` | Outlook search string for the prep call | SIEL prep |
| `review_call_search_term` | Outlook search string for the monthly review meeting | SAMSUNG SIEL ACMC monthly service review |
| `contract_type` | Almost always "Enterprise" | Enterprise |
| `notes` | Anything unusual about this customer's process | — |

IMS Org ID and Primary EO are **not** stored in the table — always fetch them fresh from Aura each month, since they can change.
