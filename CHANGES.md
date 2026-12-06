# Changes

The latest changes only. The full history is in [CHANGELOG.md](CHANGELOG.md).

## Unreleased
- Documentation only: added `CHANGES.md` for the latest changes.
- Tests only: reworded two comments in `tests/lang_test.php` that the code checker read as commented-out code.

## [0.8.2] - 2026-11-07

### Security
- Regenerate releases the session lock before it waits for the AI, so the teacher's other pages no longer wait up to
  the AI timeout.
- An edited question, answer or feedback is limited to 2000 characters per field (counted as characters, so
  Japanese is not penalised).
- The direct API endpoint must start with `https://`, so the API key is never sent unencrypted. `http://` is accepted
  only for `localhost`, `127.0.0.1` and `::1`, for a model running on the same server. A site that saved another
  `http://` endpoint gets "Direct API mode is selected but not fully set up" until an administrator changes it.
