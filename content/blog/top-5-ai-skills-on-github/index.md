---
title: "The Top 5 AI Skills on GitHub (Most-Starred, 2026)"
date: 2026-11-28
description: "The five most-starred AI agent skill collections on GitHub, what each one does, and the exact command to install it, plus a bonus pack for marketing."
thumbnail: ./thumbnail.jpg
tags: [ai, ai-skills, github, claude, productivity]
draft: false
---

If you commented **SKILLS** on my "What is GitHub?" reel, this is the list I promised.

Quick recap: an **AI skill** is a small folder with a `SKILL.md` file inside. It's a set of plain-English instructions (sometimes with a script or two) that teaches an AI agent how to do one job well. Install a skill once, and your agent picks it up whenever the job comes up. No retraining and no long prompts to paste every time.

Thousands of these skills are shared on GitHub. Below are the five most-starred skill collections right now, what each one is good for, and how to install it.

## The quick list

| # | Skill collection | GitHub stars | Best for |
|---|---|---|---|
| 1 | [Skills For Real Engineers](https://github.com/mattpocock/skills) | 334K | Small, practical skills for everyday coding and planning |
| 2 | [Superpowers](https://github.com/obra/superpowers) | 328K | Making your agent plan before it builds |
| 3 | [ECC](https://github.com/affaan-m/ECC) | 312K | A complete engineering system with 1,000+ skills |
| 4 | [Anthropic Skills](https://github.com/anthropics/skills) | 201K | Official skills for Word, PDF, PowerPoint, Excel and design |
| 5 | [Ponytail](https://github.com/DietrichGebert/ponytail) | 200K | Getting less code, lower cost and fewer tokens from your agent |

Star counts were checked on 28 November 2026. They change every day, so the order can shift.

## 1. Skills For Real Engineers (mattpocock/skills)

**334K stars · 39 skills · works with Claude Code, Codex, GitHub Copilot, Gemini CLI, Cursor and more**

This is Matt Pocock's personal set of skills, the ones he uses every day. The idea is "real engineering, not vibe coding": each skill is small and does one thing, and you can edit it to fit how you work.

A few highlights:

- **grill-me**: the agent interviews you with sharp questions before it writes anything, so it builds what you actually want.
- **to-spec** and **to-tickets**: turn a rough idea into a written spec, then into a list of tasks.
- **tdd** and **diagnosing-bugs**: write tests first, and track bugs down step by step instead of guessing.
- **code-review**: a structured review of a change before you merge it.

**Install in Claude Code:**

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

**Any other agent:**

```bash
npx skills@latest add mattpocock/skills
```

## 2. Superpowers (obra/superpowers)

**328K stars · 15 skills · works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot CLI, Kimi Code and more**

Superpowers changes how your coding agent works from the very first message. Instead of jumping straight into code, it asks what you're really trying to build. Then it shows you a short design to approve, writes a step-by-step plan, and works through the plan while checking its own work.

The skills trigger automatically, so you don't have to remember to call them. The main ones are **brainstorming**, **writing-plans**, **test-driven-development**, **systematic-debugging** and **verification-before-completion**.

**Install in Claude Code:**

```text
/plugin install superpowers@claude-plugins-official
```

Each agent has its own install command. The [README](https://github.com/obra/superpowers) lists them all.

## 3. ECC (affaan-m/ECC)

**312K stars · 1,000+ skill files · works with Claude Code, Codex and Kimi Code**

ECC is the biggest collection on this list. Rather than a handful of skills, it's a whole system for your agent: plan, test, build, review, verify, remember, improve. It also includes memory and security tools, so the agent carries lessons from one session to the next.

It's free and MIT-licensed. There's a paid hosted version (ECC Pro, from $19 per seat a month) for private repos, but you don't need it to use the skills.

**Install (guided setup):**

```bash
npx ecc-universal@2.2.3 setup
```

> ECC's own README warns about copies: install it only from the official repo or its official npm package.

## 4. Anthropic Skills (anthropics/skills)

**201K stars · 19 skills · made by Anthropic, the company behind Claude**

These are Anthropic's own example skills, including the ones behind Claude's ability to create real files. If you're a business owner rather than a developer, start here.

- **docx, pptx, xlsx, pdf**: create and edit Word documents, PowerPoint decks, Excel sheets and PDFs.
- **brand-guidelines** and **theme-factory**: keep everything in your brand's colours and fonts.
- **frontend-design**: better-looking web pages and app screens.
- **skill-creator**: helps you build your own skills.

If you're on a paid Claude.ai plan, these skills are already built in. In Claude Code, run:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

Anthropic says these skills are for demonstration and learning, so the versions inside Claude may behave a little differently.

## 5. Ponytail (DietrichGebert/ponytail)

**200K stars · works with Claude Code and Codex**

Ponytail puts a quiet senior developer inside your agent: the one who replaces fifty lines with one. Before writing anything new, it checks what's already in your project and reuses it. It never cuts validation, security or accessibility to save lines.

Its author's own benchmark found **53% less code, 41% less time and 26% lower cost**. Treat those figures as the author's claims. It also adds `/ponytail-review` and `/ponytail-audit` commands that review your code like the person who gets paged when it breaks.

**Install in Claude Code** (two separate prompts):

```text
/plugin marketplace add DietrichGebert/ponytail
```

```text
/plugin install ponytail@ponytail
```

## Bonus for business owners: Marketing Skills

The top five lean toward developers. If you run a business, the one I'd add is [Marketing Skills](https://github.com/coreyhaines31/marketingskills) by Corey Haines (63K stars, 53 skills). It covers **SEO audits, copywriting, conversion (CRO), cold email, pricing, ads and launches**. Every skill first reads a shared `product-marketing` file about your business, so the advice fits your product rather than coming out generic.

```bash
npx skills add coreyhaines31/marketingskills
```

## Before you install any skill

Skills are instructions your agent will follow, and some include scripts that run on your computer. A few habits keep you safe:

- **Install from the official repo.** Popular skills get copied, and copies can be changed. Check that the GitHub owner matches the one in this post.
- **Read the `SKILL.md` first.** It's plain English and takes two minutes.
- **Start with one collection.** Installing several at once can give your agent overlapping instructions. Mattpocock's README even warns against installing the same set twice.

## How I picked these

I ranked public GitHub repositories that are mainly collections of `SKILL.md` agent skills by star count on 28 November 2026. I left out apps and tools that only ship a skill alongside something else, such as MCP servers.

Want help setting AI up for your team, or a website that's built to grow? [Email us at hello@animux.dev](mailto:hello@animux.dev).
