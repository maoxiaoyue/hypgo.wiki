# hyp docker — Build Docker Image

Build a Docker image for the current HypGo project based on config.yaml settings.

## Usage

```bash
hyp docker
```

## Build Process

Uses a multi-stage Dockerfile:

```
Stage 1 (builder) → Compile Go binary (CGO_DISABLED=1)
Stage 2 (runtime) → Copy binary + config + static files to minimal image
```

## Related Commands

- [hyp run](hyp-run_en.md) — Run locally
- [hyp health](hyp-health_en.md) — Health check
