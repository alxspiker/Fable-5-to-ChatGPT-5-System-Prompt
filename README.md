# Fable to ChatGPT 5 System Prompt

A clean ChatGPT 5 port of a Claude Fable-style system prompt.

This repository is a prompt-porting project. It converts a custom Claude/Fable-oriented system prompt into a ChatGPT/OpenAI-compatible structure. The goal is not a blind text swap. The goal is to preserve the useful assistant behavior while removing platform-specific assumptions that do not work in ChatGPT.

## What this includes

- A converted ChatGPT 5 system prompt
- The original Fable-style source prompt
- Conversion notes explaining what changed
- A clean repo structure for tracking future revisions

## Why this exists

Large custom prompts often become tightly coupled to one provider's runtime. The original prompt contained Claude-specific identity language, Anthropic product references, `{antml:*}` tool syntax, artifact storage behavior, MCP app language, file-path assumptions, and search/tool instructions.

Those rules do not directly transfer to ChatGPT. This project rewrites those sections into ChatGPT-compatible behavior while keeping the useful parts: clear tool-use policy, cautious web browsing, file handling, safety boundaries, tone rules, citation expectations, and structured assistant behavior.

## Repository structure

```text
fable-to-chatgpt5-system-prompt/
├── README.md
├── LICENSE
├── prompts/
│   └── CHATGPT5-FABLE-CONVERTED-SYSTEM-PROMPT.mkd
├── source/
│   └── CLAUDE-FABLE-5.md
├── docs/
│   └── FABLE-TO-CHATGPT5-CONVERSION-NOTES.md
└── .gitignore
```

## Files

### `prompts/CHATGPT5-FABLE-CONVERTED-SYSTEM-PROMPT.mkd`

The main converted system prompt. Use this as the ChatGPT 5-compatible version.

### `source/CLAUDE-FABLE-5.md`

The original source prompt used as the input for conversion.

### `docs/FABLE-TO-CHATGPT5-CONVERSION-NOTES.md`

Notes explaining the major translation decisions, including which Anthropic-specific sections were removed, renamed, or replaced.

## Conversion goals

The conversion follows these principles:

1. Preserve useful behavior rules.
2. Remove false model identity claims.
3. Replace Anthropic-only tool syntax with ChatGPT/OpenAI-compatible wording.
4. Translate Claude artifact and file assumptions into ChatGPT-style file and tool behavior.
5. Keep safety, citation, copyright, and browsing rules explicit.
6. Avoid pretending both platforms expose the same runtime features.

## Notable translation areas

- Claude/Fable identity was replaced with ChatGPT 5 identity language.
- Anthropic product references were replaced with OpenAI/ChatGPT-oriented references.
- `{antml:*}` blocks were removed.
- Claude artifact storage assumptions were replaced or marked as platform-specific.
- MCP app behavior was translated into connector/tool-selection guidance.
- File path assumptions were rewritten for ChatGPT-style sandbox/file workflows.
- Web-search behavior was adapted to ChatGPT browsing and citation expectations.
- Safety and refusal behavior was preserved where generally applicable.

## Usage

Copy the converted prompt from:

```text
prompts/CHATGPT5-FABLE-CONVERTED-SYSTEM-PROMPT.mkd
```

Then use it as a system prompt, developer prompt, custom GPT instruction base, or prompt-engineering reference.

## Recommended first commit

```text
chore: initialize ChatGPT 5 prompt conversion repo
```

## Suggested topics

```text
chatgpt
gpt-5
system-prompt
prompt-engineering
custom-instructions
openai
claude
prompt-porting
llm-tools
ai-safety
agent-prompts
developer-prompts
```

## Disclaimer

This project is an independent prompt conversion. It is not affiliated with, endorsed by, or sponsored by OpenAI, Anthropic, Claude, or ChatGPT.

The prompt may need additional editing depending on the exact environment where it is used. Hosted ChatGPT, API-based agents, local model wrappers, and custom orchestration frameworks expose different tool systems.

## License

MIT License, unless you choose a different license.
