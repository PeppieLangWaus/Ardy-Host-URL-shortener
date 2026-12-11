# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

## [1.0.4] - 2026-12-11
### Fixed
- Update the container image to Node 24 on Alpine to pick up security fixes.

## [1.0.3] - 2026-12-10
### Security
- Update vulnerable dependencies, including the ones that handle incoming requests (Express, body-parser, proxy-addr, qs).

## [1.0.2] - 2026-12-10
### Added
- Log rejected API key attempts on link creation, with the client IP and path but never the submitted key.

## [1.0.1] - 2026-08-18
### Fixed
- Resolve the real visitor IP from Cloudflare's `CF-Connecting-IP` header instead of relying solely on `req.ip`, and updated `trust proxy` to account for Cloudflare as an added hop in front of Traefik — so per-IP rate limiting on link creation and redirects keeps working correctly once traffic is proxied through Cloudflare.
