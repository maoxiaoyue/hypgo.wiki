# hyp restart — Zero-Downtime Restart

Perform a zero-downtime hot restart. **Unix only.**

## Usage

```bash
hyp restart
```

## Flow

```
1. Send SIGUSR2 signal
2. Fork new process (pass listener FD)
3. New process starts accepting connections
4. Old process stops accepting new connections
5. Old process waits for in-flight requests (30s timeout)
6. Old process exits
```

No connections are dropped — old and new processes briefly overlap.

## Limitations

- **Not supported on Windows** — no SIGUSR2 signal

## Related Commands

- [hyp run](hyp-run_en.md) — Start application
- [hyp health](hyp-health_en.md) — Verify health after restart
