# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-15

### Added (developed 2026-08-16, first tagged in this release)
- **"Build it" flow**: hand a video to your local **Codex CLI** or **Claude Code**
  and get real files back: a runnable project, a step-by-step `guide.html`, a
  `study.html` explainer, or a `drill.html` question bank. Content type is
  detected automatically and can be overridden before the run.
- Auto-detects installed coding agents and lists their models; shows what the
  agent is doing (planning, checking, writing files) without fake percentages.
- In-app preview of generated HTML, Markdown and code; "just give me the
  command" mode writes a `TASK.md` instead of running the agent.

### Changed
- Agent runs are about 3.5× faster: the task brief shrank from 12.8 KB to
  1.6 KB for build tasks, and reasoning effort defaults to `medium` (configurable
  through `CLI_EFFORT`). Measured on the same brief: 13.9 min at `xhigh` vs.
  3.8 min at `medium`, with the same 18 questions produced.
- The progress heartbeat only shows lines that describe an action, never the
  echoed task brief.

### Fixed
- **Codex CLI could not start on Windows.** The sanitized environment passed to
  agent subprocesses kept only Unix variables, so Node-based CLIs crashed at
  startup (exit 134) without `SYSTEMROOT`, and could not find `%APPDATA%\npm`
  or their login files. Windows now keeps the variables child processes need,
  and `%APPDATA%\npm` is added to the agent search path.
- `CONTRIBUTING.md` had a placeholder clone URL and listed only three of the six
  test files.

### Infrastructure
- Backend tests run on Linux **and Windows** in CI, through pytest.
- New regression test that actually launches a child process with the
  sanitized environment.
- Tag-driven release workflow; `CHANGELOG.md`, `SECURITY.md`, issue forms.

## [1.0.0] - 2026-08-13

Initial open-source release: local FastAPI + React app that turns YouTube videos
and articles into timestamped knowledge cards, with whole-video Q&A, deep-vision
mode, Obsidian export, bilingual UI and six card output languages.

[1.1.0]: https://github.com/chang416/youtube-card-reader/compare/5422b39...v1.1.0
[1.0.0]: https://github.com/chang416/youtube-card-reader/tree/5422b39
