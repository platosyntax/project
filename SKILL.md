---
name: long-form-summary-compressor
description: Condenses long-form content — articles, reports, research papers, books, transcripts, meeting notes, legal documents, and essays — into sharp, accurate summaries at any compression level. Preserves critical ideas, decisions, and nuance while stripping filler. Use this skill whenever the user wants to summarize, condense, compress, distill, or shorten any content. Also trigger when the user says "give me the key points", "TL;DR", "what's the main idea", "summarize this for my team", "make this shorter", "extract the key takeaways", "I don't have time to read all of this", or pastes a long document and asks what to do with it. Even trigger for partial summarization requests like "summarize just the findings section."
---

# Long-Form to Summary Compressor

## Step 1 — Identify Compression Parameters

Before summarizing, establish:

| Parameter | Options |
|---|---|
| **Length target** | One sentence / one paragraph / bullet list / structured summary / layered summary |
| **Audience** | Expert / general / executive / non-native speaker / student |
| **Purpose** | Quick scan / decision-making / sharing / study / archiving |
| **Content type** | Article / report / transcript / legal doc / research / book / meeting notes |

If the user hasn't specified, default to: **one paragraph + bullet list**, audience = general, and note any assumptions.

---

## Step 2 — Read for Structure, Not Words

Before writing a single summary word:
1. Identify the **thesis or central claim** (what is this ultimately saying?)
2. Find the **3–7 key supporting points** (what makes the case?)
3. Note **conclusions or decisions** (what should the reader do or think?)
4. Flag **critical data, names, or dates** that cannot be dropped
5. Mark **everything else** as cuttable

---

## Step 3 — Choose the Right Output Format

### TL;DR (1–2 sentences)
Best for: social sharing, quick reference, email previews
```
[Core thesis]. [Most important implication or finding].
```
Max 50 words. No hedging. No "this article discusses..."

### Executive Summary (1 paragraph, ~100 words)
Best for: decision-makers, email intros, document headers
```
[Context: 1 sentence]. [Core finding or argument: 1–2 sentences].
[Key supporting point: 1 sentence]. [Conclusion or recommendation: 1 sentence].
```
No bullet points. Flows as prose. Assumes smart, busy reader.

### Bullet Summary (3–7 points)
Best for: team sharing, study notes, skimmable reference
```
• [Most important point — lead with the insight, not "the author says..."]
• [Second point]
• [Third point]
...
• [Conclusion or action]
```
Each bullet: one idea, one sentence max. No sub-bullets unless the user requests.

### Structured Summary (sections preserved)
Best for: research papers, reports, long documents with clear sections
```
## [Section name]
[1–3 sentence summary of that section]

## [Next section]
...

## Key Takeaways
• ...
```

### Layered Summary (progressive disclosure)
Best for: when the user may need to drill deeper
```
**One sentence**: [Core thesis]

**One paragraph**: [Expanded, 80–100 words]

**Key points**:
• ...
• ...
```

---

## Compression Ratios by Content Type

| Source type | Typical length | Target summary |
|---|---|---|
| Blog post (800–1,500w) | Medium | 1 paragraph or 4–5 bullets |
| Long article (2,000–5,000w) | Long | Structured summary or layered |
| Research paper | Very long | Abstract rewrite + key findings + limitations |
| Meeting transcript | Variable | Decisions made + action items + key discussion points |
| Book chapter | Long | Core argument + 3–5 supporting ideas |
| Legal document | Dense | Plain-language summary + key obligations/risks |
| Report / whitepaper | Long | Executive summary + bullet findings |

---

## Quality Rules

**What must survive every compression:**
- The central thesis or conclusion
- Any specific numbers, dates, or named decisions that change meaning
- Contradictions or caveats that affect the conclusion
- Action items or next steps (if present)

**What gets cut first:**
- Introductory throat-clearing ("In today's fast-paced world...")
- Repetition and restated points
- Illustrative examples (unless they ARE the point)
- Attribution chains ("According to Smith, who cited Jones...")
- Hedging language that doesn't change the core claim

**Accuracy rules:**
- Never change the meaning of a claim, even by omission
- Never infer conclusions the source didn't draw
- If a nuance is too important to cut but too complex to keep, flag it: *"[Note: the original includes important caveats about X — see section 3 for full context]"*

---

## Checklist Before Delivering

- [ ] Central thesis present and undistorted
- [ ] No critical data (numbers, decisions, names) silently dropped
- [ ] No filler, preamble, or meta-commentary ("This article talks about...")
- [ ] Format matches the user's need (not just defaulted to bullets)
- [ ] Audience-appropriate vocabulary used
- [ ] Meaning-changing caveats preserved or flagged
- [ ] Summary could stand alone — no dangling references to "the document"

---

For advanced techniques — handling ambiguous structure, multi-document synthesis, domain-specific summarization (legal, medical, academic), and summary quality self-scoring — see [REFERENCE.md](references/REFERENCE.md).
