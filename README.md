# mise-acli-plugin

[mise](https://mise.jdx.dev/) plugin for the official [Atlassian CLI](https://developer.atlassian.com/cloud/acli/guides/introduction/).

## Installation

```bash
mise plugins add acli https://github.com/vkopio/mise-acli-plugin.git
```

## Usage

```bash
# List available versions
mise ls-remote acli

# Install latest version
mise install acli@latest

# Use it
acli --help
```

## Authentication

After installation, you need to authenticate with Atlassian:

```bash
acli auth login
```

For more details, see the [official documentation](https://developer.atlassian.com/cloud/acli/guides/how-to-get-started/).
