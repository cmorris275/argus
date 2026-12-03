The flow is:
1. Names + descriptions: ChatGPT identifies relevant skills.
2. SKILL.md: It reads the selected skill’s full instructions.
3. Referenced files: It opens the SQL, documentation, or other resources needed for that particular request.
Context can live in both SKILL.md itself and the supporting files it references.

For your SQL example, SKILL.md might explain which report to run and how to interpret it; the .sql file contains the actual query. Simply putting a file in the folder doesn’t guarantee it gets read—reference it explicitly and explain when to use it.



Handling ambiguity around dates:

You need **explicit rules for choosing both the dataset and its date basis**, plus instructions to clarify when those rules don’t produce a clear answer.

Descriptions help ChatGPT select a skill, but descriptions alone won’t reliably resolve something like “How did campaigns perform last month?” That could mean responses received last month, MQLs created last month, or pipeline generated last month.

I’d structure yours in three layers.

**1. Give each skill a precise description**

Include the metric, governing date, and boundaries that distinguish it from nearby skills. For example:

```yaml
name: mql-analysis
description: Analyze MQL cohorts by MQL date, including follow-up and conversion outcomes. Use for leads that became MQLs during a period. Campaign-association dates and pipeline-generation dates belong to separate reporting workflows.
```

This makes the distinction available during skill selection.

**2. Create one shared reporting definitions file**

Document the vocabulary and date meanings once, then reference it from every analytics skill. For example:

| User wording | Possible interpretation | Date basis |
|---|---|---|
| “Became an MQL,” “MQLs generated” | MQL cohort | MQL date |
| “Pipeline generated,” “SAOs created” | Opportunity reporting | Your documented pipeline-generation date |
| “Campaign responses” | Campaign-member reporting | Your documented response or association date |
| “Campaign performance” | Multiple possible reports | Clarification may be needed |

Treat those as illustrative mappings—you’d fill this with your actual definitions.

Also distinguish **cohort dates from outcome dates**. “Pipeline from October MQLs” means selecting the October MQL cohort and examining its pipeline outcomes. “Pipeline generated in October” selects a different population.

**3. Put an ambiguity check at the beginning of every analytics skill**

A separate routing skill can help with broad questions, but users may invoke an individual skill directly. Each skill should therefore enforce the same check before running a query.

Here’s instruction language you can adapt:

```markdown
## Resolve reporting intent before querying

Read the shared reporting definitions in
[reporting-definitions.md](../shared/reporting-definitions.md).

Identify:
- The metric or business question.
- The population or cohort.
- The date field governing inclusion.
- The reporting period.
- Any separate cutoff for downstream outcomes.

Use explicit wording and established conversation context to resolve
these choices. Apply documented synonyms from the definitions file.

If multiple plausible interpretations would materially change the
included records or the meaning of the result, ask one concise
clarifying question before executing SQL. Explain the alternatives
in business language.

Do not silently substitute the selected skill's default date field
for an ambiguous user request.

If the request is clear, proceed without asking for confirmation.

In the result, state the date basis and reporting period.
```

The shared-file path must match your actual package layout.

For example, when someone asks **“Show me October campaign pipeline,”** the clarification could be:

> Do you mean pipeline generated in October and attributed to campaigns, or pipeline attributed to people who engaged with campaigns in October?

Finally, **test selection as well as calculations**. Give the plugin clear prompts, ambiguous prompts, synonyms, and questions with two different dates. Check whether it chooses the right report, asks only when needed, and states the date basis. Instructions improve consistency; those tests reveal where your definitions still overlap.