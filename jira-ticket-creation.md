# Filing the two Service Review Jira tickets directly (bypassing the wiki form)

The "MSIO - ACMC Service Review Form" wiki page (https://wiki.corp.adobe.com/spaces/neolane/pages/2924461014/MSIO+-+ACMC+Service+Review+Form) is a live JS form that POSTs to Jira when clicked in a browser — it cannot be automated by editing the wiki page. Instead, replicate what the button does by calling the Jira API directly via the `corp-jira` connector's `bulk_create_jira_issues` tool.

## Two tickets per customer per month

**Ticket 1 — CPGNREQ (Request)**
- `project.key`: `CPGNREQ`
- `issuetype.id`: `10201`
- `components`: `[{"id": "179411"}]`
- `customfield_31100` (Engagement Model): `{"id": "137965"}`
- `customfield_13312` (Customer Name): plain text, e.g. `"Samsung SIEL"`
- `customfield_24302` (Customer Contract): `{"id": "159103"}` for ACMS - Enterprise
- `customfield_35301` (Customer IMS Org ID): plain text, e.g. `"80163DBE5A3CC3DC0A495EC2@AdobeOrg"`
- `customfield_14502` (a fixed status-type field): `{"id": "58205"}`
- `customfield_14808` (MSEO Assignee): `{"name": "<jira-username>"}` — derive the Jira username from the person's Adobe email prefix (e.g. `neagarwa@adobe.com` → `neagarwa`)
- `customfield_21702` (Review Type): `{"id": "176351"}` for ACMC Operations
- `customfield_25904` (Start Date/Time = Prep Date): ISO 8601 with offset, e.g. `"2026-08-19T06:00:00.000+0000"`
- `customfield_25905` (End Date/Time = Review Date): same format
- `customfield_15321` (doclink): a JQL search URL of the form:
  `https://jira.corp.adobe.com/issues/?jql=project%20%3D%20CPGNREQ%20AND%20component%20%3D%20%22ACMS%20-%20Service%20Review%20Assignment%22%20AND%20%22Customer%20IMS%20Org%20ID%22%20%3D%20%22<url-encoded IMS Org ID>%22`
- `labels`: `["ACMS_Service_Review","SRV3.1","Ticket-Cleanup","MSIO-P2TWiki","Rundeck_Job_Pending"]`
- `customfield_20801` (Assigned Team): `{"id": "128801"}`
- `reporter.name`: the Transition Manager's Jira username (e.g. `"hpaliwal"`)
- `summary`: `"[Normal][<Customer Name>]: Adobe Campaign Managed Services <Month> <Year> Service Review"`
- `description` (Jira wiki-markup table):
  ```
  ||Question||Response from Transition Manager||
  | Customer Name : | <Customer Name> |
  | Customer IMS Org Id : | <IMS Org ID> |
  | Customer Tenant ID : | <Tenant ID> |
  | Service Review Prep Date : | <prep date, YYYY-MM-DDTHH:MM> |
  | Service Review Date : | <review date, YYYY-MM-DDTHH:MM> |
  | Engagement Model : | Service Review |
  | Review Type : | ACMC Operations |
  | Customer Contract : | ACMS - Enterprise |
  | Service Review Description : | <link to that month's renamed deck on SharePoint>
  Note:* The metrics will be collected for last 30 days. |
  ```

**Ticket 2 — CPGNCX (companion tracking ticket)**
Same `issuetype.id: "10201"`, `reporter`, `summary`, `description`, `customfield_13312`, `customfield_35301`, `customfield_20801` as above, but:
- `project.key`: `CPGNCX`
- `components`: `[{"id": "249502"}]`
- `labels`: `["ACMS_Service_Review","Ticket-Cleanup","MSIO-P2TWiki"]`
- None of the other CPGNREQ-specific custom fields (24302, 31100, 14502, 14808, 21702, 25904, 25905, 15321) apply.

## Critical: verify before AND after creating (connector is flaky)

The `corp-jira` connector has intermittently failed with `unable to get local issuer certificate` — sometimes for a single call, sometimes for 10+ minutes. This has caused a **self-contradictory bulk response** in practice (e.g. reporting "successful: 0, failed: 5" out of 12 issues, with duplicate/incomplete entries) even though **zero** issues were actually created.

**Never trust the bulk_create response alone.** For every run:
1. **Before creating**, run `search_jira_issues` with JQL like:
   `project in (CPGNREQ, CPGNCX) AND summary ~ "<Month> <Year> Service Review" AND created >= -30d`
   to confirm tickets for this customer/month don't already exist (avoid duplicates if a prior run partially succeeded).
2. **Attempt bulk_create_jira_issues.** If `test_jira_auth` or the bulk call fails with a certificate/connection error, retry a few times with short pauses — this is usually transient.
3. **After the response — regardless of what it claims — re-run the same verification search** to confirm which tickets actually exist. Only report success for tickets you can independently confirm via search. If some customers' tickets are missing after retries, retry only the missing ones (never blindly re-run the full batch, to avoid duplicates for the ones that did succeed).
4. If verification is inconclusive after 3 full attempts, stop and flag it clearly rather than guessing — do not fabricate a "done" status.
