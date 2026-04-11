# Yeet Workflows

## Host Bootstrap

Use `yeet init root@<host>` to bootstrap a machine host. Keep the distinction
clear between the SSH machine host used here and the catch host used later for
service operations.

## Common Deployment Paths

### Compose

Preferred path:

```bash
yeet run <svc> ./compose.yml
```

Use `--env-file` when the compose stack depends on uploaded environment files.
Use `--pull` when the operator expects fresh remote images.

### Dockerfile

Preferred path:

```bash
yeet run <svc> ./Dockerfile
```

### Binary

Preferred path:

```bash
yeet run <svc> ./bin/<svc> -- --app-flag value
```

### Existing Registry Image

Preferred path:

```bash
yeet run <svc> nginx:latest
```

### Push And Run Local Image

Preferred path:

```bash
yeet docker push <svc> <local-image>:<tag> --run
```

## Supporting Flows

- shell access: `yeet ssh`
- image refresh for compose: `yeet docker update <svc>`
- tailscale setup: `yeet tailscale --setup`

## Workflow Rules

- identify artifact type before suggesting a command
- confirm host targeting assumptions
- keep compose expectations explicit, especially around image refresh and
  env-file handling
