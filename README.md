# UEFN Verse Language Skill

An agent skill that gives AI coding agents a compact reference for Verse, the programming language of Unreal
Editor for Fortnite (UEFN). The skill is hand-edited, with a focus on readability and accuracy.

## What a skill is

A skill is a folder of instructions that a coding agent, such as Claude Code, loads when a task needs it. When you
ask your agent to write, review, or fix Verse code, it reads this skill's `SKILL.md` (the most common mistakes and an
index), and then only the reference files that the task needs. The rest stays out of its context.

## Scope

The skill covers the Verse language: expressions, failure, effects, types, classes and interfaces, containers,
control flow, concurrency, client prediction with `<predicts>`, modules and access, persistence, and primitives. It
is written for people who already work in UEFN, so it does not teach Verse from scratch. Where the compiler behaves
differently from the Book of Verse, the reference files say so.

It does not cover the Fortnite and Unreal Engine APIs, such as devices, Scene Graph, or UI. It also leaves out editor
tasks, such as placing devices.

## Installation

You need an agent that supports skills, such as Claude Code, Codex, Cursor, or OpenCode.

- **Any of those agents:** with Node.js installed, run this in your island project's folder:
  ```
  npx skills add VandaGames/uefn-verse-language
  ```
  UEFN's Unreal Assistant panel currently does not start your agent in your island project's folder. To use the
  skill there, install it for all your projects instead:
  ```
  npx skills add VandaGames/uefn-verse-language -g
  ```
- **Claude Code, by hand:** copy this folder to `.claude/skills/uefn-verse-language/` inside your island project,
  so that everyone who works on the project gets it. To use it in all your projects and in UEFN's Unreal Assistant
  panel, copy it to `~/.claude/skills/uefn-verse-language/` instead.

Your agent picks the skill up whenever a task involves Verse. You can also ask for it by name.

Epic's UEFN MCP server complements this skill: it lets your agent build your Verse code and read the compiler's
errors itself.

## Feedback

Feedback is welcome. Please open an issue for a statement that is wrong or no longer matches the compiler, a
mistake that agents keep making, or anything that is hard to follow. Include your UEFN release when you report a
compiler difference.

You can also reach Vanda Games on X: https://x.com/Vanda_Games

## License

[CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/). You may use the skill for any purpose,
commercial use included, and you may adapt it for your own use. You may share it only unchanged and with credit.
It comes as is, without warranty.
