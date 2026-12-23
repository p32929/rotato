# Changelog

All notable changes to rotato, newest first. Versions and dates come from the version field in `package.json`; the README's "Changelog" section has the same story by major version.

## [7.5.0] - 2026-12-07

### Added
- Provider summary: a chip counts the providers that work without an API key; hover or tap it to list them.

## [7.4.2] - 2026-12-07

### Changed
- The provider summary counts only enabled providers; disabled ones stay in each list, marked off, and can still get an access key.

## [7.4.1] - 2026-12-07

### Fixed
- Adding a provider checks for a taken name or base URL before testing any key.

## [7.4.0] - 2026-12-07

### Changed
- One base URL, one provider: adding a provider (or changing its base URL) onto a URL another provider already uses is refused, naming that provider. The server enforces it too, without touching setups that already share a URL.

## [7.3.0] - 2026-12-07

### Added
- Add access keys from the provider summary: each provider in the "no access key" list has an Add key button, plus Add to all.

## [7.2.0] - 2026-12-07

### Added
- Provider summary at the top of the Providers tab: counts providers with no access key, no default model, and fully set up; a name jumps to that provider.

### Changed
- The login password box is focused on load, after signing out and after the rate-limit countdown.
- Tailwind is served from the repo instead of a CDN, so the panel needs nothing from outside.

## [7.1.0] - 2026-11-23

### Added
- Proxy picking: proxies are green (fast) or red; each request takes a random green one no other request is using and moves on to the next on failure. Background checks keep the list current.
- Refresh & test: one button in the Proxy tab fetches fresh lists and tests every proxy; how often it runs is set in the Proxy tab.
- More free proxies: the auto-fetched pool also pulls proxifly lists and HTTP proxies (about 10,000 candidates).
- Providers without a key: leave the keys empty when adding a provider, and it works if its models list answers without one.
- Paste many keys at once; each is tested, the working ones are added and the failed ones stay in the box.
- Key tests can go through the proxy or direct, and the Proxy tab can select all or none.
- Request logs show the model each request asked for, and one row per rotated key with its status and proxy.
- The proxy list is kept across restarts.
- The app version is shown in the admin header, and a spinner while the panel loads.
- Testing progress on Test all and on each key.

### Changed
- Proxy on means proxied: with few or no green proxies a request reuses one or takes a red one rather than going direct.
- Deleting a provider's last key keeps the provider: it is switched off and moved to the end until you add a key.
- Test all and Copy .env ask for the admin password again first.
- The Logs tab is always live while open.

### Fixed
- Dialogs no longer jump around while live logs update.
- Many fixes across the proxy pool, requests, admin API, panel, Telegram bot and logs: a bad URL no longer crashes the server, streams no longer hang when every key is rate-limited, stricter login and session handling, and Telegram replies are no longer dropped when formatting is rejected.

## [7.0.0] - 2026-10-30

### Added
- Status code ranges and comparisons in `[STATUS_CODES:...]` and the Settings default, mixed with commas: `403, 420-429, >=500`. Settings refuses anything it can't read.
- Per-key values for `{placeholders}` in a provider's URLs (`token|accountId=abc`), so providers like Cloudflare Workers AI rotate across accounts.
- Custom models URL for any provider.
- Test all: one button checks every key of every provider without spending tokens.
- Keys are validated even for providers without a `/models` endpoint.
- A models browser for each provider, with context limit, price, max output and capabilities, and only the sorts and filters that provider supports.
- Outbound proxy support (HTTP, SOCKS4 and SOCKS5), per provider, with an auto-fetched pool of free proxies ranked by speed.
- Request logs that can be kept on disk for a number of days.
- The provider base URL can be edited, and is checked before saving.
- Copy a ready `curl` command for `/models` or `/completions`.
- Default status codes for the Telegram bot and model search in the bot.
- The port can come from `.env` or the shell.

### Changed
- Redesigned admin panel: collapsible providers with expand/collapse all, an Add provider dialog, drag-to-reorder keys, light/dark/auto theme and a full phone layout.
- Logs became a searchable, sortable table, with a richer response viewer.

### Removed
- The keep-alive ping setting: it pinged the server from inside itself, so it couldn't keep a free host awake.
- **Breaking**: the old `400+` and `400=+` status code forms. Use `>400` and `>=400` instead.

### Fixed
- A deleted provider reappeared after a refresh.
- Requests through a bad proxy could hang forever; they are now time-limited and retried through another proxy.
- Gemini rejected requests that sent both `max_tokens` and `max_completion_tokens`.
- The Telegram bot fell asleep and had other errors.

## [6.0.0] - 2026-04-01

### Added
- Telegram bot: chat with any model from Telegram, with model selection, conversation history, and image input and output.
- File logging of API requests.
- Settings panel for the Telegram bot.
- A duplicate key check before adding a key.

### Changed
- Password box focused on load, logs sorted newest first, disabled providers shown at the bottom.

### Fixed
- Streamed responses were not shown in the logs.

## [5.0.0] - 2026-03-25

### Added
- Streaming support: responses are piped through without buffering.
- Turn individual API keys or whole providers on and off.
- Reorder API keys to control rotation order.
- Per-key usage counts in the admin panel; logs show which key was used and which failed.
- Login is blocked for a while after failed attempts.

### Fixed
- Saving model name history.
- CORS errors.

## [4.0.1] - 2025-10-05

### Added
- Choose which status codes trigger a key rotation, per request, through a header.
- Optional access key per provider.
- Default model per provider, with a history you can clear.
- Rename providers.
- Copy buttons inside the input boxes and for the base URL.
- A simple home page; `/` now opens the admin panel.

### Changed
- **Breaking**: API endpoints changed from `/provider/v1/*` to `/provider/*`; the version part now comes from the provider's base URL. Copy the curl command from the admin panel to see the new form.
- The `.env` file is kept formatted and in alphabetical order.

### Fixed
- Deleting a provider.
- Problems with versions and trailing slashes in base URLs.

## [3.0.3] - 2025-09-22

### Added
- A button to copy the `.env` file.

### Fixed
- The API response dialog.

## [3.0.2] - 2025-08-15

### Added
- Sticky header and notifications, and a reload button.

### Fixed
- Duplicate entries in the API logs.

## [3.0.1] - 2025-08-15

### Added
- Copy a ready `curl` command.
- Logs of the last 100 requests.

### Changed
- New toast notifications.

### Fixed
- Wrong Gemini API URL.

## [3.0.0] - 2025-08-12

### Added
- Add several OpenAI- or Gemini-compatible providers.

### Changed
- Redesigned admin panel.

### Fixed
- Base URL mismatches.

## [2.0.0] - 2025-08-11

### Added
- Admin panel to manage providers without editing files.

### Changed
- Better API key rotation.

## [1.0.0] - 2025-08-01

### Added
- First version: API key rotation for OpenAI- and Gemini-compatible APIs.
