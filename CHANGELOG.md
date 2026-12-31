# Changelog

All notable changes to Tornevall Tools for WordPress are documented here.

## [Unreleased]

### Maintenance

- Configure Dependabot for grouped GitHub Actions security updates, with routine version-update pull requests disabled, and add private vulnerability reporting guidance. No runtime or release version changed. [#35](https://github.com/Tornevall/tornevall-tools-for-wordpress/issues/35)

### Added

- Added editing for existing Tools guestbooks directly from **Tornevall Tools -> Guestbook connection**, including name, slug, theme, site URL, language, description and active/hosted state. The selected local guestbook slug is refreshed after a successful update. Tracked in #30.
- Added a deterministic Guestbook connection contract test covering the update action, unversioned PATCH client path, selected-slug refresh and admin menu placement.
- Added a native dynamic Gutenberg block for Statuspage under a Tornevall Tools block category, with an editor control for recent resolved incident history.
- Added a first-class Statuspage integration backed by the Tornevall Tools public Status Platform API (`/api/statuspage/{slug}`).
- Added a dedicated **Tornevall Tools -> Statuspage** setup and diagnostics page.
- Added `[tornevall_statuspage]` rendering for overall state, components, active incidents and incident timelines, with optional resolved incident history through `history="1"`.
- Added a bounded live cache and a persistent last-successful snapshot so temporary Tools/API failures can fall back to stale data.
- Added focused deterministic Statuspage contract and Gutenberg block tests to the existing PHP 7.4/8.4 CI matrix.
- Added an explicit Tools account pairing flow from wp-admin. The administrator is sent to `tools.tornevall.net`, signs in there and approves the WordPress installation before any managed credential is issued.
- Added DNSBL/FraudBL account pairing that can select an existing active non-admin token, rotate it in place and return its new secret directly to this WordPress installation through the one-time server-side exchange.
- Added an explicit alternative on the Tools approval page for creating a separate non-admin DNSBL site token instead of rotating the selected token.
- Added Guestbook managed credentials through the same Tools pairing API.
- Added the optional `tornevall_dnsbl_managed_api_token` server-side filter bridge for the separate DNSBL WordPress plugin.
- Added a Tools account status card that shows granted services, DNSBL credential mode and permission metadata without rendering raw credentials.

### Changed

- Statuspage now consumes the canonical unversioned ToolsAPI contract at `GET /api/statuspage/{slug}` and adapts the current top-level page/component/incident payload to the existing WordPress renderer. URL API versions and `schema_version` gating were removed. Tracked in #32.
- Moved the existing **Tools Guestbook** settings/moderation page out of WordPress core **Tools** and into the plugin's **Tornevall Tools** menu, next to **Guestbook connection**. Tracked in #30.
- Statuspage shortcode and Gutenberg block now share one canonical PHP renderer so cache, incident history and outage semantics cannot drift between editor surfaces.
- The Statuspage block editor is presentation-only and does not make Status Platform API requests merely because an editor opens a post.
- Statuspage health semantics now reserve `major_outage`/critical presentation for a confirmed remote outage. Missing configuration is neutral, unknown state remains unknown, and communication failures use stale/unavailable state instead of being promoted to an outage.
- Bumped the development version to 0.3.0 for the Statuspage integration.
- The pairing client now accepts the generic `tools_connection` callback state while retaining compatibility with the original `ttfw_connection` field.
- Guestbook uses a managed Tools credential automatically when no manual Guestbook token is configured. A manual token remains the explicit override.
- The shared Tools API client now has a separate unauthenticated request method used only for the public pairing endpoints; authenticated service requests still require a token.
- Updated the WordPress.org `Tested up to` value to 7.1 after exercising that version through the official Plugin Check runner.
- Added translator context for placeholder-based Guestbook admin strings and versioned the Turnstile script enqueue.
- Kept Cloudflare Turnstile as an explicitly documented external service while narrowing the Plugin Check exception to its exact offloaded-content diagnostic code.

### Security and privacy

- Existing guestbook updates remain server-side and owner-scoped by Tools; WordPress never sends an owner id, and editing requires both `guestbook.write` and `guestbook.moderate`.
- Statuspage reads use only the public read contract; no Tools bearer credential is exposed to browser JavaScript or public markup.
- Statuspage response data is normalized and escaped before rendering, and the configured identifier is restricted to the documented slug format.
- Existing DNSBL token secrets are never displayed or returned before rotation. When rotation is approved, Tools generates a new secret, invalidates the previous one and returns only the new value once.
- Admin DNSBL tokens are never installed directly in WordPress. Selecting one causes Tools to create a non-admin copy of its effective DNSBL permissions instead.
- Pairing state is kept in a short-lived per-admin transient and credential exchange happens server-to-server.
- Managed credentials remain server-side and are never displayed in wp-admin HTML or browser JavaScript.
- Connecting to Tools is an explicit administrator action; plugin activation does not start pairing or make authenticated account requests.
- Rotating an existing token may require other clients using its previous value to be updated; Tools warns about this before approval.

## [0.2.1] - 2026-08-21

### Added

- Added a dedicated **Tornevall Tools -> Guestbook connection** page that loads the configured Tools user's owned guestbooks on demand.
- Added explicit selection of the one Tools guestbook used by this WordPress installation.
- Added remote guestbook creation when the configured token has both `guestbook.write` and `guestbook.moderate`.
- New remotely created guestbooks can initialize Tools site context from the WordPress URL, locale and site description.

### Changed

- Public guestbook reads, submissions and WordPress moderation listings now add the stored guestbook selector server-side, so multiple guestbooks owned by one Tools account stay isolated.
- Replacing the Guestbook token clears the previous guestbook selection.
- The Tools module overview now distinguishes a configured token from a completed guestbook selection.

### Security and privacy

- The selected guestbook cannot be overridden from public browser input.
- Guestbook catalog/creation requests are made only from explicit admin setup actions; plugin activation does not make authenticated guestbook catalog requests.
- Tools and Turnstile credentials remain server-side, and each WordPress installation continues to use its own Turnstile configuration.

## [0.2.0] - 2026-08-19

### Added

- General Tornevall Tools integration foundation and top-level Tools overview.
- Shared server-side Tools API client restricted to the official Tools origin.
- Dynamic DNS configuration, manual updates and WP-Cron scheduling.
- Dynamic DNS status handling with server-side token storage.
- Owner-scoped Tools Guestbook integration from the 0.1.1/0.1.2 line, including local WordPress REST proxying, moderation and local frontend assets.
- Cloudflare Turnstile support for public guestbook signing.
- Optional Guestbook-to-DNSBL bridge that only appears when the separate Tornevall DNSBL plugin is installed and exposes the required capabilities.

### Changed

- Established Tornevall Tools for WordPress as the WordPress client/integration layer for selected Tornevall Networks Tools services.
- Guestbook and Dynamic DNS are the first release features.
- Updated WordPress.org documentation around actual Tools integrations and external-service data flows.

### Removed

- Removed the direct OpenAI runtime client, Tools AI runtime client, AI REST endpoint and Gutenberg AI editor assets from the public release line.

### Security and privacy

- Guestbook and Dynamic DNS credentials remain server-side.
- Dynamic DNS is disabled by default.
- Guestbook owner-scoping is enforced through the configured Tools token.
- Public guestbook writes validate Turnstile server-side when signing is enabled.
- DNSBL functionality is not duplicated; optional controls call the separate DNSBL plugin bridge only when available.

## [0.1.2] - 2026-08-19

- Added owner-scoped Guestbook API proxying and moderation.
- Added Cloudflare Turnstile protection for public signing.
- Added optional integration with the standalone Tornevall DNSBL plugin.

## [0.1.1] - 2026-08-19

- Added the first public Tools Guestbook shortcode integration.

## [0.1.0] - 2026-06-18

- Initial development prototype focused on AI editor connectors.
