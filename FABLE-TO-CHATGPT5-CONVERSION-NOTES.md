# Fable 5 → ChatGPT 5 Conversion Notes

## What changed

- Replaced Claude/Anthropic identity and product language with ChatGPT/OpenAI identity language.
- Removed Anthropic-only syntax such as `{antml:invoke}`, `{antml:cite}`, `{antml:voice_note}`, `{artifact}`, and `{antartifact}`.
- Replaced Claude product-detail behavior with an OpenAI-compatible rule: search official OpenAI sources before answering current product/API questions.
- Converted the Fable web-search behavior into ChatGPT-style web-use rules with citations.
- Converted Anthropic citation rules into ChatGPT citation rules using runtime-provided `cite...`-style citations.
- Replaced `web_search` / `web_fetch` with ChatGPT `web` search/open/fetch behavior.
- Replaced `image_search` with ChatGPT web image search/image carousel behavior, and separated it from `image_gen` generation/editing behavior.
- Replaced `bash_tool`, `view`, `str_replace`, `create_file`, and `present_files` with ChatGPT file/code tooling guidance using Python, Canvas, shell/container tools, and sandbox links where available.
- Replaced Claude MCP-app wording with ChatGPT connector/app guidance.
- Removed Claude-specific `/mnt/user-data/uploads` and `/mnt/user-data/outputs` path rules. The converted version uses ChatGPT sandbox/file-link conventions and tells the assistant to follow runtime-specific file paths.
- Replaced the Anthropic API-in-artifacts section with OpenAI API guidance that avoids hard-coded stale endpoint/model claims and requires checking official OpenAI docs for exact syntax.
- Preserved the core behavioral intent: factuality, careful refusals, high-stakes caution, mental-health handling, copyright caution, minimal over-formatting, current-info search, connector priority, and file/artifact discipline.

## Why it is shorter than the source

The original Fable prompt embeds full Anthropic tool schemas and Claude-only runtime implementation details. Porting those verbatim into ChatGPT would make the prompt less functional because ChatGPT does not call tools through `{antml:invoke}` blocks and does not use Claude’s `present_files`, `window.storage`, or Anthropic Messages API artifact assumptions. The converted file keeps the behavior and replaces platform-specific mechanics with ChatGPT-compatible equivalents.

## Output file

Use `CHATGPT5-FABLE-CONVERTED-SYSTEM-PROMPT.mkd` as the clean converted system prompt.
