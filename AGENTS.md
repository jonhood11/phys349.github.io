# PHYS 349 public-site instructions

## Public boundary

- This repository is public and student-visible. Treat every committed file and
  state entry as public.
- Do not add private planning, solutions not intended for release, student
  records, grades, credentials, private correspondence, or restricted material.
- Authoritative course planning belongs in the sibling private repository.
- Read `_STATE.md` before publication work and update it only with public-safe
  facts.

## Published course style

- The site uses Jupyter Book 2 / MyST Markdown.
- Inside Markdown tables, use `\vert` rather than `|` in inline LaTeX ket
  notation.
- Preserve the established structure: `# Lecture X.Y - Topic Name`, "Where We
  Left Off", numbered `## Part N:` sections, `###` subsections, summary, and
  "What's Next" preview.
- Use `{admonition}` with the established tip, warning, note, important, and
  question classes; use question-class iClicker prompts, `{dropdown}` for
  optional material, and tip-class "Check Yourself" prompts.
- Use `{code-cell} python` blocks and `:tags: [hide-input]` where appropriate.
- Preserve the established `QuantumCircuit`, `Statevector`, `Operator`, and
  `AerSimulator` import patterns.
- Prefer physical intuition, hardware connections, interferometer analogies,
  analytical verification, computational confirmation, and active learning.
- Qiskit's top wire is qubit 0 and the rightmost ket position; explain the
  ordering when it matters.

## Continuity

- `_STATE.md` records only publication-safe deployment and content status.
- Distinguish drafted or copied material from committed, pushed, and live
  material.
