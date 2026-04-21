# Long-Form Summary Compressor — Reference

## Table of Contents
1. [Handling Difficult Source Material](#difficult-sources)
2. [Domain-Specific Summarization](#domains)
3. [Multi-Document Synthesis](#multi-doc)
4. [Summary Quality Self-Scoring](#quality)
5. [Audience Adaptation Guide](#audience)
6. [Anti-Patterns to Avoid](#anti-patterns)

---

## 1. Handling Difficult Source Material {#difficult-sources}

### No Clear Thesis
Some content (transcripts, stream-of-consciousness notes, exploratory essays) lacks a single central claim.

**Strategy**: Identify the *dominant topic* instead, and summarize as "what was discussed / explored" rather than "what was argued / concluded." Flag this to the user:
> *"This content doesn't advance a single thesis — it explores [topic]. Summary reflects the main threads discussed."*

### Contradictory Content
The source makes conflicting claims (e.g., a debate transcript, a document with revisions, or an internally inconsistent report).

**Strategy**: Surface the contradiction explicitly. Don't silently resolve it.
> "The report argues X in section 2, but contradicts this in section 5, where it states Y. The conclusion sides with Y."

### Extremely Dense / Technical Content
Academic papers, technical specs, legal filings — high information density, specialized vocabulary.

**Strategy**:
- Summarize the *structure* first (what type of document is this, what is it trying to accomplish)
- Then summarize the *content* (what it finds/argues/requires)
- Use the audience parameter to decide how much jargon to preserve vs. translate

### Very Long Content (10,000+ words)
Books, full reports, long transcripts.

**Strategy**: Hierarchical summarization
1. Summarize each section/chapter individually (1–3 sentences each)
2. Then write a master summary from those section summaries, not from re-reading the whole source
3. Offer layered output: section summaries + master summary

---

## 2. Domain-Specific Summarization {#domains}

### Research Papers
Standard structure: Abstract → Introduction → Methods → Results → Discussion → Conclusion

Summary template:
```
**Question**: [What the paper investigates]
**Method**: [How they studied it, in plain language]
**Finding**: [Primary result — be specific, include key numbers]
**Implication**: [What this means / why it matters]
**Limitations**: [Major caveats, if any]
```
Never omit limitations for research — they're part of the finding.

### Legal Documents
Priority hierarchy for summarization:
1. Parties involved and their roles
2. Core obligations (what each party must do)
3. Key dates and deadlines
4. Conditions, exceptions, and carve-outs
5. Consequences of breach
6. Governing law and jurisdiction

Always add: *"This is a plain-language summary only. Review the original document for binding terms."*

### Meeting Transcripts
Three things every meeting summary must include:
1. **Decisions made** (explicit or implicit)
2. **Action items** (who does what by when)
3. **Open questions / parking lot** (unresolved items)

Optional: brief context on what was discussed to give decisions meaning.

Format:
```
## Decisions
- [Decision 1]
- [Decision 2]

## Action Items
- [ ] [Person] — [Task] — [Deadline if stated]

## Open Questions
- [Unresolved item]

## Discussion Summary (optional)
[1–2 paragraph overview of what was covered]
```

### Financial Reports / Earnings Calls
Priority: Numbers first, narrative second.

Must preserve: Revenue, growth %, key metrics, guidance (forward-looking statements), major risks cited.
Can cut: Boilerplate disclosures, repetitive segment descriptions, operator transitions.

### Medical / Clinical Content
Summarize for the stated audience (patient vs. clinician vs. researcher) — vocabulary shifts significantly.

For patient-facing summaries:
- Grade 6–8 reading level
- Define any medical terms used
- Emphasize: what this means for *you*, what you should do

Always add: *"This summary is for informational purposes. Consult a healthcare professional for medical advice."*

---

## 3. Multi-Document Synthesis {#multi-doc}

When summarizing multiple documents on the same topic:

### Step 1 — Summarize individually first
Produce a brief summary of each source independently before attempting synthesis. This prevents one dominant source from overriding others.

### Step 2 — Map agreement and conflict
| Point | Doc A | Doc B | Doc C |
|---|---|---|---|
| [Claim] | ✅ Agrees | ✅ Agrees | ❌ Contradicts |

### Step 3 — Synthesize
Write a unified summary that:
- States the areas of consensus
- Explicitly names disagreements and which sources hold which position
- Notes any gaps (things one source covers that others ignore)

### Step 4 — Attribute selectively
Only cite sources when the attribution changes meaning (e.g., a finding unique to one study, or a claim only one source makes).

---

## 4. Summary Quality Self-Scoring {#quality}

Before delivering, run this internal check. Score each dimension 1–3.

| Dimension | 1 (Poor) | 2 (OK) | 3 (Good) |
|---|---|---|---|
| **Accuracy** | Changed or lost key meaning | Minor drift | Faithful to source |
| **Compression** | Too long / too short | Slightly off | Appropriate ratio |
| **Completeness** | Missing critical info | Minor gaps | All essentials present |
| **Clarity** | Hard to follow | Some friction | Easy to read |
| **Audience fit** | Wrong register | Slightly off | Matches audience |

Only deliver when all dimensions score 2 or higher. Fix anything scoring 1 before output.

---

## 5. Audience Adaptation Guide {#audience}

Same source, different summaries:

**Source**: A 40-page climate science report

**For a general reader**:
> "A new report finds that global temperatures are on track to rise by 2.5°C by 2100 if current trends continue — higher than the 1.5°C target set by the Paris Agreement. The main drivers are coal power and deforestation. The report calls for immediate cuts to industrial emissions and investment in reforestation."

**For a policy executive**:
> "The report projects 2.5°C warming under current policy trajectories, exceeding Paris targets. It identifies energy transition (coal phase-out) and land use (deforestation reversal) as highest-leverage intervention points. Key recommendation: binding emissions caps in G20 manufacturing sectors by 2030."

**For a student**:
> "**What it's about**: Scientists studied where Earth's temperature is headed if we don't change anything.
> **What they found**: Temperatures could rise 2.5°C by 2100 — more than scientists say is safe.
> **Why it matters**: Higher temperatures cause more extreme weather, sea level rise, and ecosystem damage.
> **What needs to happen**: Cut coal use and stop deforestation — fast."

---

## 6. Anti-Patterns to Avoid {#anti-patterns}

| Anti-pattern | Example | Fix |
|---|---|---|
| **Meta-summary opener** | "This article discusses the topic of..." | Start with the actual point |
| **Passive compression** | Copying sentences with a few words removed | Rewrite in your own words |
| **False synthesis** | Combining two separate claims into one | Keep distinct claims distinct |
| **Dropped qualifiers** | Source says "may cause" → summary says "causes" | Preserve the hedge |
| **Inflated bullet count** | 12 bullets for a 500-word post | Cap at 5–7; merge related points |
| **Conclusion burial** | Leading with background, ending with the finding | Lead with the finding |
| **Assumed context** | Summary references "the company" with no antecedent | Name it; summary must stand alone |
| **Artificial certainty** | Source is speculative; summary sounds definitive | Mirror the source's confidence level |
