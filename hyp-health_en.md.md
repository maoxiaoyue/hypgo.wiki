# hyp health — Health Check

Check the health status of a running HypGo application.

## Usage

```bash
hyp health
```

## Checks

- Server status (running / shutting down / unreachable)
- Protocol in use (HTTP/1.1, HTTP/2, HTTP/3)
- Uptime
- Active connections

## Internal Use

Used internally by `hyp restart` to verify the new process is ready before shutting down the old one.

## Related Commands

- [hyp run](hyp-run_en.md) — Start application
- [hyp restart](hyp-restart_en.md) — Zero-downtime restart
