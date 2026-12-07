---
layout: page
title: Resources
eyebrow: Further material
lead: Readings, slides and tools that go with the day.
permalink: /resources/
---

## Slides

The slides of the four lectures, as shown on 7 December 2026.

- [Part 1. How AI agents work (PDF)]({{ '/assets/slides/nwoi-part1-how-ai-agents-work.pdf' | relative_url }})
- [Part 2. Getting good results from an agent (PDF)]({{ '/assets/slides/nwoi-part2-getting-good-results-from-an-agent.pdf' | relative_url }})
- [Part 3. Agent Skills and Safety (PDF)]({{ '/assets/slides/nwoi-part3-agent-skills-and-safety.pdf' | relative_url }})
- [Part 4. Inside AI agents: how they learn, and why they misbehave (PDF)]({{ '/assets/slides/nwoi-part4-inside-ai-agents.pdf' | relative_url }})

## Keynote

- Steven Pemberton (CWI), [*Vibe coding: The Midas Touch*](https://homepages.cwi.nl/~steven/Talks/2026/12-03-amsterdam/) (December 2026). Slides of his keynote talk.

## Slides from the CWI course

The day is based on the first three sessions of the CWI course
[AI Agents in Practice]({{ site.event.course_url }}). The course slides go
into more detail than the day.

- [Session 1. Fundamentals of AI Agents (PDF)](https://cwi-aiagents-lectures.github.io/assets/slides/01-fundamentals.pdf)
- [Session 2. Working Effectively with AI Agents (PDF)](https://cwi-aiagents-lectures.github.io/assets/slides/02-working-effectively.pdf)

## Readings

A short selection from the course readings. They need no background in
computer science.

### How AI agents work

- Anthropic, [*Building Effective Agents*](https://www.anthropic.com/research/building-effective-agents) (2024).

### Getting good results from an agent

- Anthropic, [*Effective Context Engineering for AI Agents*](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (2025).
- Chroma, [*Context Rot: How Increasing Input Tokens Impacts LLM Performance*](https://www.trychroma.com/research/context-rot) (2025).

### Agent Skills and Safety

- Barry Zhang, Keith Lazuka, Mahesh Murag (Anthropic), [*Equipping Agents for the Real World with Agent Skills*](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) (2025).
- Simon Willison, [*The Lethal Trifecta for AI Agents*](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) (2025).
- Anthropic, [*Claude Code documentation on skills and sandboxing*](https://code.claude.com/docs/en/skills). The sandboxing page is at code.claude.com/docs/en/sandboxing.

### Inside AI agents

- Jack Clark and Dario Amodei (OpenAI), [*Faulty Reward Functions in the Wild*](https://openai.com/index/faulty-reward-functions/) (2016). The boat race game CoastRunners.
- OpenAI, [*Detecting Misbehavior in Frontier Reasoning Models*](https://openai.com/index/chain-of-thought-monitoring/) (2025). What reasoning traces show during training.
- Jeffrey Ladish, Jeremy Schlatter and Benjamin Weinstein-Raun (Palisade Research), [*Shutdown Resistance in Reasoning Models*](https://palisaderesearch.org/research/shutdown-resistance) (2025).

## Agent tools

- [Claude Code in the Claude desktop app](https://code.claude.com/docs/en/desktop) (Anthropic)
- [Codex in the ChatGPT desktop app](https://learn.chatgpt.com/docs/app) (OpenAI)

See [Before you come]({{ '/setup/' | relative_url }}) for how to install one.

## Agent Skills to try

The published skills from Part 3. Skim a skill before you add it to your agent.

- Jane Street, [*socratic-tutor*](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor). A strict tutor that teaches by asking questions. Add it, then say "teach me" and a topic. In a plain chatbot, paste its `SKILL.md` into the chat.
- Anthropic, [*anthropics/skills*](https://github.com/anthropics/skills). About 20 skills, including skill-creator, docx and pdf.
- Orchestra Research, [*AI-Research-SKILLs*](https://github.com/Orchestra-Research/AI-Research-SKILLs). About 98 skills for AI research, such as paper writing and academic plotting.
- K-Dense AI, [*scientific-agent-skills*](https://github.com/K-Dense-AI/scientific-agent-skills). About 177 skills for science, such as literature review and statistical analysis.
- Jesse Vincent, [*superpowers*](https://github.com/obra/superpowers). About 15 skills for software work, such as brainstorming and systematic debugging.

Counts are approximate, as of December 2026.

## Try it yourself

- [Tiktokenizer](https://tiktokenizer.vercel.app/) shows how text is split
  into tokens.
