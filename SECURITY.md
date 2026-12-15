# Security

YouTube Card Reader runs on your own machine and binds to `127.0.0.1` only.

- API keys you enter in Settings are saved to `settings.json` in the project
  folder (or read from `.env`); both are listed in `.gitignore`. Do not paste
  either file into an issue.
- The "Build it" flow starts your local Codex CLI or Claude Code in a dedicated
  output folder (`~/Documents/YCR 實作產出` by default) with a sanitized
  environment: proxy and API-key variables from the parent process are not
  passed on.
- Video transcripts and articles are untrusted input. If you find a way for a
  video's content to make the agent act outside its output folder, please
  report it privately.

## Reporting a vulnerability

Please use GitHub's [private vulnerability reporting](https://github.com/chang416/youtube-card-reader/security/advisories/new)
rather than a public issue. Include the version or commit, steps to reproduce,
and the impact.
