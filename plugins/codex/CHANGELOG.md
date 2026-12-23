# Changelog

## 1.5.0

- Run the standard tier on GPT-6.3 Astra at medium effort instead of GPT-6.1 Sol. It now matches hard; quick, expert and maximum are unchanged.

## 1.4.0

- Run `/codex:review`, `/codex:adversarial-review` and the stop-time review gate on the hard tier by default, not on the Codex config default. The review commands accept `--tier`, `--model` and `--effort`.

## 1.3.0

- Run the hard, expert, and maximum tiers on GPT-6.3 Astra (medium, high, high). Quick and standard are unchanged; GPT 6.2 stays excluded.
- Bring the README and routing skill in line with the real tier table.

## 1.1.0

- Rebrand the marketplace and plugin metadata for Acterion distribution.
- Add GPT-5.6 quick, standard, hard, expert, and maximum task tiers.
- Add backend and domain-engineering specialist agents and commands.
- Replace GPT-5.4 XML-heavy prompting guidance with compact GPT-5.6 agentic routing and control-loop skills.

## 1.0.0

- Initial version of the Codex plugin for Claude Code
