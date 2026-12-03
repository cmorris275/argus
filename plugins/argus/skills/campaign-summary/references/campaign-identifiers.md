# Campaign identifiers for reporting

Use this rule for campaign summaries, campaign-member detail, event dashboards and campaign-filtered expansion attribution. It changes campaign input resolution, not metric definitions, attribution joins or reporting grain.

## Resolve the supplied identifier

- Default an unspecified “campaign ID”, including a bare numeric business ID, to `mops_campaign_id`. When asked which ID is needed, ask for the **MOPS Campaign ID** and mention that a Salesforce campaign URL or record ID is also accepted. Do not require a Salesforce ID when a MOPS ID is available.
- Trim surrounding whitespace and compare identifiers as text using exact equality (or an exact `IN` list). Preserve leading zeros; do not cast to numbers, use partial matching, or impose a fixed digit count. Bind values or escape them safely.
- An explicitly supplied Salesforce campaign record ID, a valid 15- or 18-character Salesforce Campaign ID beginning with `701`, or the Campaign record ID extracted from a Salesforce campaign URL resolves through `campaign_id`. An explicitly named `mops_campaign_id` takes precedence over format detection. Keep both identifier namespaces distinct; do not silently try the other field after a miss.
- Continue to accept requested campaign-name searches. Disclose multiple matches and resolve the intended scope instead of choosing one arbitrarily.

## Verify and apply the mapping

Resolve the ID against the campaign-member source named in the selected reporting SQL, or another verified campaign metadata source. For MOPS IDs, use an exact text match on the trimmed `mops_campaign_id`; for Salesforce IDs, match `campaign_id`. Deduplicate identifier-pair lookup rows only. Verify each requested MOPS ID maps to one Salesforce campaign and that the mapped Salesforce campaign has one nonblank MOPS ID. Repeated member rows for the same pair are expected and are not ambiguity.

Do not use a reporting-date-filtered cohort alone to decide that an ID does not exist. Distinguish a known campaign with no activity in the selected cohort from a missing mapping. A null/blank identifier is missing, not zero. Account for each requested ID. Report missing or ambiguous mappings and ask for clarification before reporting affected totals; do not combine several Salesforce campaigns under one MOPS ID silently. Continue independent work for resolved campaigns when useful.

Apply the resolved exact filter inside `campaign_member_cohort` before aggregation for campaign summary and member detail. For expansion attribution, use the SQL's verified member-to-campaign mapping and avoid multiplying attribution rows. For Salesforce operational reads, resolve the MOPS ID through verified metadata to the Salesforce record ID; inspect the schema rather than guessing a CRM field name. If source access is unavailable, state that the mapping/report could not be verified; never invent a match or treat a lookup failure as zero performance.

## Present the campaign clearly

Lead human-readable reporting labels with **MOPS Campaign ID**, alongside the campaign name; retain the separately labelled **Salesforce Campaign ID** or record link for traceability. Preserve both `mops_campaign_id` and `campaign_id` in raw exports where supplied by the selected query. Do not rename raw columns, replace attribution keys, change campaign grain, or roll up multiple campaigns as part of this default change.
