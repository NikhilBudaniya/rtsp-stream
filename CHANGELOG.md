# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-03-27

### Added
- Initial `rtsp-stream` release.
- `VideoStream` thread-based RTSP reader with automatic reconnection.
- Reconnect backoff controls and connection lifecycle callbacks.
- Pytest suite for connection, reconnection, and property behavior.
- Added `requirements.txt` and `requirements-dev.txt`.