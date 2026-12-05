---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Beautiful Prose

Beautiful Prose helps you keep up with **many agent conversations at once**. You can skim a reply, switch threads and pick up where you left off hours later. Less rereading means **less fatigue**.

## Example

In this exchange from [SKILL.md](SKILL.md), the agent is drafting a LinkedIn post.

> You asked for a **LinkedIn post** introducing Beautiful Prose in its own style. I’ve kept it **concise** (R1) and used the **current version of the skill** (R2), as you requested.
>
> Asking me to write “in beautiful prose” or “en belle prose” turns on **all three options**. You can also ask for just the ones you want.
>
> **L · Readable**. **Bold text** draws your eye to the words that carry the idea. Skim them to find the passage worth reading in full.
>
> **A · Asynchronous**. Each reply briefly recalls **what we’re working on**, **what you asked for** and **where we are now**. You can come back hours later and pick up the thread.
>
> **I · Interactive**. Each question or choice has a **short, stable label**. You can reply “A — shorten the recap” and I’ll know which passage to revise.
>
> Two items are still open.
>
> - **P3**. Decide whether to publish a **minor release or a patch**.
> - **P7**. Ask a friend to **review the post**.

## Installation

**With APM**, run this command from your project directory. [APM installation guide](https://microsoft.github.io/apm/consumer/install-packages/)

```sh
apm install kiao-lp/skill-beautiful-prose
```

**With npm**, run the skills CLI from your project directory and select your agent when prompted. [Skills CLI guide](https://github.com/vercel-labs/skills)

```sh
npx skills add kiao-lp/skill-beautiful-prose
```

**In KIAO**, start a conversation with **Coder**, which already includes the skill. Try “Write this project update in beautiful prose.” To install it in a project, open that project with Coder and ask “Install your Beautiful Prose skill here for Codex.”
