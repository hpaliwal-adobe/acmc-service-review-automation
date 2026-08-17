# Customer registry for Monthly Service Review

One row per customer. Add new customers here as they're onboarded (see "Adding a new customer" in SKILL.md). When the user asks to run the process "for all customers," iterate over every row below.

---

## Samsung SIEL

| Field | Value |
|---|---|
| `customer_name` | Samsung SIEL |
| `sharepoint_url` | https://adobe.sharepoint.com/sites/ACCMS/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FACCMS%2FShared%20Documents%2FCustomers%2FEnterprise%2FSamsung%20Global%2FSamsung%20India%20SIEL%2FService%20Review&sortField=LinkFilename&isAscending=true&viewid=fd0c8952%2D9c90%2D457f%2D8c0b%2D2ede6f1a0b47&FolderCTID=0x012000C55BAC77C4F7674C93025A0F07A89E86 |
| `deck_name_pattern` | `SIEL ACMC Enhanced Service Review {month}` (e.g. `SIEL ACMC Enhanced Service Review August'26`) |
| `prep_call_search_term` | SIEL prep |
| `review_call_search_term` | SAMSUNG SIEL ACMC monthly service review |
| `contract_type` | Enterprise |
| `notes` | IMS Org ID and Primary EO come from Agent @Aura in Slack (#C0B15HS3N80); can be cross-checked against past JIRAs raised for this customer if needed. |

---

## Samsung SEAO

| Field | Value |
|---|---|
| `customer_name` | Samsung SEAO |
| `sharepoint_url` | https://adobe.sharepoint.com/sites/ACCMS/Shared%20Documents/Customers/Enterprise/Samsung%20Global/Samsung%20SEAO/SR |
| `deck_name_pattern` | `SEAO ACMC Enhanced Service Review {month}'{yy}` |
| `prep_call_search_term` | SEAO |
| `review_call_search_term` | Samsung SEAO: ACMC Monthly Service Review |
| `contract_type` | Enterprise |
| `ims_org_id` | C5D8694E5994D9EB0A495E34@AdobeOrg |
| `tenant_id` | samsungseao |
| `mseo_assignee_username` | hpaliwal |
| `notes` | EO: Neha Agarwal. Verify IMS org id / tenant id / MSEO assignee fresh each month via Aura. |

---

## Samsung CIS

| Field | Value |
|---|---|
| `customer_name` | Samsung CIS |
| `sharepoint_url` | https://adobe.sharepoint.com/sites/ACCMS/Shared%20Documents/Customers/Enterprise/Samsung%20Global/Samsung%20Electronics%20Russia%20(CIS)/SR |
| `deck_name_pattern` | `CIS ACMC Enhanced Service Review {month}'{yy}` |
| `prep_call_search_term` | CIS |
| `review_call_search_term` | Samsung CIS: ACMC V8 Monthly Service Review |
| `contract_type` | Enterprise |
| `ims_org_id` | 05263F7A5A268F7D0A495CED@AdobeOrg |
| `tenant_id` | samsungcis-mkt-prod3 |
| `mseo_assignee_username` | loewe |
| `notes` | EO/MSEO: Thomas Loewe. Verify fresh each month via Aura. |

---

## Samsung MENA

| Field | Value |
|---|---|
| `customer_name` | Samsung MENA |
| `sharepoint_url` | https://adobe.sharepoint.com/sites/ACCMS/Shared%20Documents/Customers/Enterprise/Samsung%20Global/Samsung%20MENA%20&%20Africa/SR |
| `deck_name_pattern` | `MENA ACMC Enhanced Service Review {month}'{yy}` |
| `prep_call_search_term` | MENA |
| `review_call_search_term` | Samsung Mena: Monthly ACMC Service Review |
| `contract_type` | Enterprise |
| `ims_org_id` | 3D4865E655DF7BD27F000101@AdobeOrg |
| `tenant_id` | samsung-mena-mkt-prod6 |
| `mseo_assignee_username` | loewe |
| `notes` | EO/MSEO: Thomas Loewe. Verify fresh each month via Aura. |

---

## Samsung EU

| Field | Value |
|---|---|
| `customer_name` | Samsung EU |
| `sharepoint_url` | https://adobe.sharepoint.com/sites/ACCMS/Shared%20Documents/Customers/Enterprise/Samsung%20Global/Samsung%20Europe/SR |
| `deck_name_pattern` | `EU ACMC Enhanced Service Review {month}'{yy}` |
| `prep_call_search_term` | Samsung Europe ACMC SR Prep |
| `review_call_search_term` | Samsung Europe - ACMC V8 Monthly Service Review |
| `contract_type` | Enterprise |
| `ims_org_id` | 470D362A62188DCD0A495F88@AdobeOrg |
| `tenant_id` | samsungeu |
| `mseo_assignee_username` | guer |
| `notes` | EO/MSEO: Vincent Guer. Verify fresh each month via Aura. |

---

## Samsung SEC

| Field | Value |
|---|---|
| `customer_name` | Samsung SEC |
| `sharepoint_url` | https://adobe.sharepoint.com/sites/ACCMS/Shared%20Documents/Customers/Enterprise/Samsung%20Global/Samsung%20Electronics%20Korea%20(HQ)/SR |
| `deck_name_pattern` | `SEC ACMC Enhanced Service Review {month}'{yy}` |
| `prep_call_search_term` | Samsung SEC: Monthly ACMC SR Prep |
| `review_call_search_term` | Samsung SEC: ACMC V8 Monthly Service Review |
| `contract_type` | Enterprise |
| `ims_org_id` | FEF0834558111A970A495CC9@AdobeOrg |
| `tenant_id` | samsungsec-mkt-prod5 |
| `mseo_assignee_username` | guer |
| `notes` | EO/MSEO: Vincent Guer. Verify fresh each month via Aura. |

---

## HDFC Bank

| Field | Value |
|---|---|
| `customer_name` | HDFC Bank |
| `sharepoint_url` | https://adobe.sharepoint.com/sites/ACCMS/Shared%20Documents/Customers/Enterprise/HDFC%20Bank/Service%20Review |
| `deck_name_pattern` | `HDFC Bank ACMC Enhanced Service Review {month}'{yy}` |
| `prep_call_search_term` | HDFC Bank: ACMC SR Monthly Prep call |
| `review_call_search_term` | HDFC Bank: ACMC Monthly Service Review |
| `contract_type` | Enterprise |
| `ims_org_id` | 3817033753EE89720A490D4D@AdobeOrg |
| `tenant_id` | hdfcbank |
| `mseo_assignee_username` | loewe |
| `notes` | EO/MSEO: Thomas Loewe. Verify fresh each month via Aura. |

---

<!--
Add additional customers below in the same format, e.g.:

## <Customer Name>

| Field | Value |
|---|---|
| `customer_name` | ... |
| `sharepoint_url` | ... |
| `deck_name_pattern` | ... |
| `prep_call_search_term` | ... |
| `review_call_search_term` | ... |
| `contract_type` | Enterprise |
| `notes` | ... |
-->
