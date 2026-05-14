# hyp run — Start Application

Start the HypGo application in development mode.

## Usage

```bash
hyp run
```

## Features

- AutoSync on startup generates `.hyp/context.yaml`
- Reads `app/config/config.yaml` (protocol, TLS, database, logger)
- Supports HTTP/1.1, HTTP/2, HTTP/3 auto-negotiation

## Related Commands

- [hyp restart](hyp-restart_en.md) — Zero-downtime restart
- [hyp context](hyp-context_en.md) — Manually generate manifest
