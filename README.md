# Agent Skills

Seven independent skills for capturing knowledge, reviewing decisions, editing drafts and resumes, and keeping conversations focused. Install any combination with [skills.sh](https://skills.sh/).

| Skill | When to use it | What you get |
| --- | --- | --- |
| [article-capture](skills/article-capture/SKILL.md) | Share an article, a link to read or a forwarded post. | The new ideas, any caveats and a list of notes changed. |
| [learning-capture](skills/learning-capture/SKILL.md) | Study a topic, save a takeaway or explain why you started a personal project. | A short update to your study notes or a project card. |
| [critical-thinking](skills/critical-thinking/SKILL.md) | Compare options or review a plan. | Assumptions to test, trade-offs and a recommendation. |
| [grill-me-light](skills/grill-me-light/SKILL.md) | Clarify a plan before implementation. | A recommendation and only the questions that could change the decision. |
| [in-short](skills/in-short/SKILL.md) | Ask for `$in-short` explicitly. | A very brief answer, even at the expense of grammar. |
| [unslop](skills/unslop/SKILL.md) | Ask `$unslop` to edit a draft. | A rewrite that cuts filler and keeps your meaning and tone. |
| [resume-editor](skills/resume-editor/SKILL.md) | Review an engineering CV or tailor it to a role and market. | A comparison with current vacancies, a focused summary and bullets that show your contribution and results. |

[Unslop](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) comes from Cursor’s pstack plugin under the [MIT license](skills/unslop/LICENSE).

Only the two capture skills need a Knowledge Base.

## Install for Codex

```sh
npx skills add qwertylangs/agent-skills -g -a codex --copy \
  --skill article-capture learning-capture critical-thinking grill-me-light in-short unslop resume-editor
```

Omit any names you don't need. The command installs independent copies in your user skills directory.
To update them later, run `npx skills update -g article-capture learning-capture critical-thinking grill-me-light in-short unslop resume-editor` with the names you installed.

## Try Resume Editor

Attach your CV and, if you have one, a job posting. Try this prompt.

> $resume-editor Tailor my CV for backend engineering roles in Germany. Show which requirements I meet and suggest metrics I can verify.

The skill compares your experience with 3–5 current postings and links to them in the review. It flags gaps and suggests [ways to measure impact](skills/resume-editor/references/metrics.md) when figures are missing. See the [before-and-after examples](skills/resume-editor/references/examples.md).

## What is a Knowledge Base?

A **Knowledge Base** is the existing folder of Markdown notes you want the agent to read and update.
Its **root** is the starting directory for finding topics, creating notes and maintaining indexes.
An Obsidian vault works well. A plain folder works too.

For example, consider this vault.

```text
MyVault/
├── Daily/
├── Knowledge/
│   ├── AI/
│   │   ├── Index.md
│   │   └── Retrieval.md
│   └── Projects/
└── Private/
```

Set the root to the full path of **MyVault/Knowledge**. That gives the skills one consistent place to look,
even when the current chat starts in a different code repository. Keep the parent vault and sibling folders outside the capture scope.

## Give the agent the path

Installing a skill supplies instructions. Only you know which directory contains the right notes.
Put the root in trusted instructions your agent receives at the start of a chat.
For Codex on your own machine, use `~/.codex/AGENTS.md`. Replace the example path with an existing directory on that machine.

```markdown
## Knowledge Base

Root: /Users/alex/Documents/MyVault/Knowledge
Language: English
Use Index.md for topic indexes. Exclude Drafts/.

Use $article-capture for shared articles and posts. For other learning
conversations and personal project goals, use $learning-capture.
Skip routine coding tasks.
```

You can also give the path directly in a chat. If it is missing or ambiguous, the agent should ask.
In a container, use the path visible **inside the container**, such as `/wiki` when you mount the knowledge folder there.
Keep machine-specific paths in your own instructions.

The path guides the agent. Filesystem permissions still control access.
For a first test, choose a scratch folder and grant write access only where needed.
The skills do not manage Git or synchronize devices.

## Try the capture skills

1. Ask `$learning-capture Explain precision and recall using five search results.`
   The agent looks for related notes and records a few takeaways and the study date.
2. Share a post about the same topic. The agent checks linked primary sources and adds useful details to the existing note.
   It leaves disputed claims out of the factual summary. Ask for analysis only to keep the files untouched.
3. Share the same post again. With no new insight or better source, the files should stay unchanged.

A typical response might read:

> Updated **Retrieval** with an example of a higher recall score. The post never measured answer quality, so I left that claim out.

## What the dates mean

The capture skills use [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) frontmatter plus two study fields.

- `created` records when the file was created. Older notes may lack a known creation date.
- `studied` records days spent studying the topic. Saving a link alone adds no study date.
- `generated.at` records the last meaningful content change.
- `sources` lists the materials used. `verified` preserves explicit checks. An agent reading a paper does not count as human review.

The agent uses these dates to see what you covered. They do not measure mastery.
