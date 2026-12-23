# Jira Export Handoff

Use this for Jira preparation, preview or export of selected User Story Creator packages. When a request includes drafting or revising the packages, complete chat delivery for that revision before asking the user to confirm export.

## 1. Read the selected source

Read the complete Workspace Markdown linked in the selected Creator response. Use the complete published chat text if the file is unavailable. Select the requested items by ID from that revision. Use each detailed package, or its complete row when the user requested single-table output. Keep dependency references as written. Resolve any ambiguous revision selection or missing source text before preparing the affected item.

## 2. Pass the original text to Helper

Give `jira-createissue-helper` the exact source path or full original text, selected item IDs and the requested operation. Include the instruction to copy the selected authored text, map it to Jira fields and compare the saved fields with that source before preview. Helper resolves the Jira destination, actual issue type and applicable field metadata and prepares the existing `.json4jira` format.

- **Summary** uses the source ID and title. Strip only the Markdown heading marker when using a package heading.
- **Description** keeps the source sections, labels, wording and order. Include Epic, Backlog Item Type, MVP Layer, the Story statement, Business Context, Pre-conditions, BDD Scenarios and Additional Details where present. For an Enabler exported as a Jira Task, preserve its Enabler label and the full authored sections in `fields.description`.
- **Acceptance Criteria** keeps every label, full criterion and original order. For a Story with a verified independent AC field, Helper writes that section's body to the file at `acPath` and the remaining Description to the file at `descPath`. When Helper's Story contract uses `descPath` alone, keep the full AC section in Description. A Task or another ordinary non-Story issue keeps any authored AC section in `fields.description`.

Apply only the necessary Jira field placement and markup conversion. For an update, apply these rules to the fields the user authorized for the confirmed ticket. Reuse a prepared file when it represents the selected source revision and the requested destination and operation.

## 3. Read back and compare before preview

Read the actual `.json4jira` and every referenced Wiki body. Compare Summary and each section label, paragraph, list item and criterion in the requested fields against the selected original. Check both directions so the comparison catches missing, changed or added business content, including extra copies. Allow only the field placement and markup changes above. A shortened section or a rewritten Story sentence requires correction even if it covers the same topic.

If they differ, correct the affected export fields from the same source and read them back again. Keep any item with an unresolved difference pending and identify the affected section. Once the saved content matches, use Helper's existing preview and confirmation for that exact package. Preview requests end at the preview. Confirmed export submits the same files.
