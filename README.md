# Spacebot OpenCode

A Docker container image for [Spacebot](https://github.com/spacedriveapp/spacebot) with browser support and [OpenCode AI CLI](https://opencode.ai) pre-installed.

## Features

- Spacebot with browser support
- OpenCode AI CLI for AI-assisted coding
- Infisical CLI for secrets management
- Node.js and npm
- Git version control

## Usage

```bash
docker build -t spacebot-opencode .
docker run -it spacebot-opencode
```

## Environment

- OpenCode Version: `latest` (configurable via `--build-arg OPENCODE_VERSION`)
- Spacebot Version: `latest` (configurable via `--build-arg SPACEBOT_VERSION`)
