# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-16

### Added

- A Render Blueprint that deploys LyEve in one click: the engine 0.66.0, LyEve Console 0.32.0 and a Render Postgres 16 database, with the console and both engine APIs on one HTTPS address through a Caddy web service.
- The engine keeps its signing key and uploads on a 1 GB disk, so a redeploy keeps everyone signed in.
- Every service has automatic deploys off. A deployment upgrades only when its owner runs a manual deploy after this repository moves its pins.

