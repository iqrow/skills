---
name: technical-writing
description: >-
  Write or revise technical documentation and explanations for a specific
  audience. Use when drafting READMEs, developer guides, tutorials, runbooks,
  API references or technical explanations, including as part of a larger
  task. Use for a final clarity pass on existing technical prose. Apply
  Strunk’s principles and Google’s technical writing guidance.
---

# Technical Writing

Identify the reader, what they already know, and what they need to do or understand. Use the user's terminology and house style. Infer the audience from the material when clear. Ask only if the answer would materially change the document.

## Start with a concise draft

Use both passes by default. When given a polished draft for a final pass, skip the first pass and preserve the author's voice and structure wherever they work. If the original is available, use it to check facts.

### Pass 1. Apply Strunk’s principles

- State the point early. Prefer a concrete subject and a precise verb. Replace “perform an inspection of” with “inspect”. Name the system when it acts and address the reader directly when they act.
- Omit needless words. Cut throat-clearing, duplicate conclusions and filler. Keep details that change a reader’s decision. Never trade a condition, warning or exception for a shorter sentence.
- Keep related words together. Place “only” next to what it limits. Distinguish “Only admins can edit tickets” from “Admins can edit only tickets”.
- Give equal ideas the same grammatical form. Keep tense consistent. Put the point of emphasis at the end of a sentence when that reads naturally. Vary sentence length and combine choppy statements when they express one idea.

### Pass 2. Make the task easy to follow

Use the guidance below selectively. Keep the concise draft unless a change helps readers find an answer, take the right action or verify a result. Avoid adding a heading or list for every sentence. For a short answer, a single paragraph may be enough.

## Organize around the reader's task

- Put common tasks first. Separate optional details, troubleshooting and reference material from the main procedure. Keep warnings before the affected action. Split long documents when different audiences need independent paths. Link related sections by task.
- Use headings that identify the action or answer. Read the headings alone to check the route through the document. Give each paragraph one topic and put its point first.
- Number steps when order matters. Start each with a command verb. Use parallel bullets for independent requirements or alternatives. Use a compact table for repeated mappings or comparisons. Introduce a list or table with the decision it helps the reader make.
- Put the expected result near the action that produces it. Distinguish what the reader does from what the system does. Keep exceptions and recovery steps near the relevant outcome.

## Make the meaning precise

Use passive voice when the actor is unknown or irrelevant. Replace ambiguous pronouns with the noun. Define unfamiliar terms on first use and use one name per concept. Avoid unnecessary acronyms, idioms and subjective claims.

Keep one main idea per sentence. Keep a condition and its consequence together when separating them would hide the connection. Cut repeated setup and empty modifiers. Preserve words that carry limits, probability or obligation.

For example, “After validation it may fail” leaves both the actor and the failure unclear. If the source identifies the importer and cause, write “The importer may reject a valid file if its name already exists.” Otherwise flag the missing information.

## Use examples and visuals where they help

Start with the smallest correct, reusable example. Show the expected output if known. Explain surprising choices in comments. Add complexity one concept at a time. Label incorrect examples clearly. Check code in a safe environment when available and distinguish tested examples from untested ones.

For a useful diagram, draft the caption first. State the takeaway, focus the image on that relationship and give a text equivalent. Split diagrams that require the reader to follow unrelated paths.

## Check the result

Read the draft aloud or review it in a different format. Walk through it as the intended reader. Check that each prerequisite appears before use and that a reader can recognize success or failure. Compare identifiers, commands, permissions, quantities, ordering, negations and caveats against the source. Flag material gaps instead of filling them with guesses. Return the requested document without an editing report unless requested.

## Sources

The first pass draws on William Strunk Jr., [The Elements of Style](https://www.gutenberg.org/ebooks/37134) (1918), as used by [Writing Clearly and Concisely](https://github.com/obra/the-elements-of-style).

The second pass is adapted and condensed from Google's [Technical Writing One](https://developers.google.com/tech-writing/one) and [Technical Writing Two](https://developers.google.com/tech-writing/two), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The combined workflow and verification checks are local additions.
