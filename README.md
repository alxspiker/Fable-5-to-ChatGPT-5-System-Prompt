# Fable to ChatGPT 5 System Prompt

A clean ChatGPT 5 port of a Claude Fable-style system prompt.

This repository contains a converted ChatGPT 5-compatible system prompt and supporting conversion notes. It is designed as a compact prompt-porting repo with all files kept directly in the repository root.

## Files

```text
.
├── README.md
├── CHATGPT5-FABLE-CONVERTED-SYSTEM-PROMPT.mkd
└── FABLE-TO-CHATGPT5-CONVERSION-NOTES.md
```

## What this includes

- `CHATGPT5-FABLE-CONVERTED-SYSTEM-PROMPT.mkd` — the main ChatGPT 5-compatible converted system prompt.
- `FABLE-TO-CHATGPT5-CONVERSION-NOTES.md` — notes explaining what changed during the conversion.
- `README.md` — this overview file.

## Why this exists

Large custom prompts often become tightly coupled to one provider's runtime. The original Fable-style prompt included Claude-specific identity language, Anthropic product references, `{antml:*}` tool syntax, artifact behavior, MCP app wording, file-path assumptions, and provider-specific search/tool instructions.

Those rules do not directly transfer to ChatGPT. This project rewrites the useful behavior into ChatGPT/OpenAI-compatible form while removing assumptions that only apply to Claude or Anthropic tooling.

## Conversion goals

The conversion follows these principles:

1. Preserve useful behavior rules.
2. Remove false or platform-specific model identity claims.
3. Replace Anthropic-only tool syntax with ChatGPT/OpenAI-compatible wording.
4. Translate Claude artifact and file assumptions into ChatGPT-style file and tool behavior.
5. Keep safety, citation, copyright, browsing, and tool-use rules explicit.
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
CHATGPT5-FABLE-CONVERTED-SYSTEM-PROMPT.mkd
```

Then use it as a system prompt, developer prompt, custom GPT instruction base, or prompt-engineering reference.

## Suggested repo description

A ChatGPT 5-compatible rewrite of a Claude Fable-style custom system prompt.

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

## Recommended first commit

```text
chore: initialize ChatGPT 5 prompt conversion repo
```

## Disclaimer

This project is an independent prompt conversion. It is not affiliated with, endorsed by, or sponsored by OpenAI, Anthropic, Claude, or ChatGPT.

The prompt may need additional editing depending on the exact environment where it is used. Hosted ChatGPT, API-based agents, local model wrappers, and custom orchestration frameworks expose different tool systems.

## License

No license is included by default. Add one if you want to define reuse, modification, or redistribution terms.
