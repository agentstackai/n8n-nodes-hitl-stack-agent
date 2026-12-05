# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project follows [Semantic Versioning](https://semver.org/).

## [0.1.3] - Unreleased

### Added

- The question is now also sent to Cerebro as a `user_query` attribute, so the
  review UI's **User Question** field is filled in for the reviewer. Previously
  it was sent only as `gen_ai.prompt` and the field showed up blank.
- New `review.status` value `"unconfirmed"`, returned when the Cerebro gateway
  times out (HTTP 502, 503, 504, or a transport timeout). A review case may still
  have been opened, so check Cerebro before assuming the answer was lost.

- An **Operation** field with a single option, **Send for Review**, as n8n's
  verification rules require every regular node to have one. Existing workflows
  are unaffected: it defaults to that option and the node's behaviour is the same.

### Changed

- Sending the answer to Cerebro now waits up to 60 seconds, to allow for a
  cold-started ingest service.
- The node does not retry a failed delivery. A gateway timeout can still leave
  the review case created, and re-sending the trace could open a duplicate.
- README documents the three `review.status` values: `pending`, `unconfirmed`
  and `failed`.

### Development

- `*.swp` editor swap files are now git-ignored.

## [0.1.2] - 2026-10-04

### Changed

- Release housekeeping; no functional change.

## [0.1.1] - 2026-10-04

### Changed

- README explains that n8n installs community nodes by exact package name, and
  documents the limitation that the question is captured only from an upstream
  item with a `chatInput`, `input`, `query` or `question` field.

## [0.1.0] - 2026-10-04

### Added

- Initial release of the **HITLStackAgent** node: sends an AI agent's answer
  (and, optionally, the upstream question and context) to Cerebro for
  non-blocking human review. The workflow continues immediately.
- **Cerebro API** credential (Base URL and API key) with a built-in connection
  test.
- Agent picker loaded from Cerebro, plus **Include Upstream Context** and
  **Context Depth** options.

### Fixed

- Package is published with public access so npm can sign provenance.
