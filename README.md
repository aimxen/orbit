# aimxen-orbit

A terminal-first project runner that keeps common tasks, environments, and deploy targets in one predictable place. Built for people who live in a shell.

## Features

- **Task Management** - Define and run common scripts in one place
- **Environment Support** - Multiple environment configurations (dev, staging, prod)
- **Deploy Targets** - Pre-configured deployment commands per environment
- **Predictable Workflow** - Same commands, every time

## Installation

```bash
# Install globally
go install github.com/aimxen/orbit@latest

# Or use as a module
go get github.com/aimxen/orbit
```

## Usage

```bash
orbit task list
orbit env set production
orbit deploy api
```

## Configuration

Create an `.orbit config.yaml` in your project root:

```yaml
tasks:
  dev: "vite dev"
  build: "vite build"
  test: "vitest run"

environments:
  development:
    deploy_target: local

  production:
    deploy_target: aws
```

## Tech Stack

- Go
- Cobra for CLI
- Viper for configuration

## Credits

Repository: [aimxen/orbit](https://github.com/aimxen/orbit)
