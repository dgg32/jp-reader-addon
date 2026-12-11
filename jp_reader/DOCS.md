# 読む Japanese Reader

Open **読む** from the sidebar, paste Japanese text, and click any word to look it up.

## Configuration

- **opencode_api_key**: your OpenCode API key, for translation, chat and the AI reading check.
- **opencode_model**, **opencode_reasoning_effort**: the model the AI features use, and how long it thinks
  (default `low`; `model` leaves it to the model, which is slower).
- **ai_suggest**: turn off to save tokens. The AI reading check then no longer corrects readings it had no
  choice for.
- **ai_sense**: turn off to stop the "✓ fits this sentence" mark, which asks the model about most words clicked.
- **ai_cache_days** (default 30, 0 = for good): how long AI answers, and the sentences they were asked about,
  are kept.

## Notes

- **Read aloud** uses Microsoft Edge's online Nanami voice, so Home Assistant needs internet for it.
- Pinned name readings are kept in the add-on's data folder: they survive updates, but uninstalling deletes them.
- The dictionary is built from Jitendex and JMnedict (both CC BY-SA 4.0).
