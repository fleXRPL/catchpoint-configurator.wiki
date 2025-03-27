# CLI Reference

This document provides a comprehensive reference for all Catchpoint Configurator CLI commands and options.

## Global Options

```bash
--client-id TEXT      Catchpoint Client ID
--client-secret TEXT  Catchpoint Client Secret
--debug              Enable debug logging
--version            Show version and exit
--help               Show help message and exit
```

## Commands

### deploy

Deploy a configuration file or directory.

```bash
catchpoint-configurator deploy [OPTIONS] PATH
```

**Options:**

- `--dry-run`: Show what would be deployed without making changes
- `--force`: Force deployment even if validation fails
- `--skip-validation`: Skip configuration validation
- `--parallel`: Enable parallel deployment
- `--timeout INTEGER`: Deployment timeout in seconds (default: 300)

**Examples:**

```bash
# Deploy a single configuration file
catchpoint-configurator deploy config.yaml

# Deploy a directory of configurations
catchpoint-configurator deploy configs/

# Dry run deployment
catchpoint-configurator deploy --dry-run config.yaml
```

### validate

Validate a configuration file or directory.

```bash
catchpoint-configurator validate [OPTIONS] PATH
```

**Options:**

- `--strict`: Enable strict validation
- `--schema PATH`: Use custom validation schema
- `--output FORMAT`: Output format (json, yaml, text)

**Examples:**

```bash
# Validate a single configuration file
catchpoint-configurator validate config.yaml

# Validate with strict mode
catchpoint-configurator validate --strict config.yaml
```

### list

List existing configurations.

```bash
catchpoint-configurator list [OPTIONS]
```

**Options:**

- `--type TEXT`: Filter by test type
- `--status TEXT`: Filter by status
- `--format FORMAT`: Output format (table, json, yaml)
- `--search TEXT`: Search by name or description

**Examples:**

```bash
# List all configurations
catchpoint-configurator list

# List web tests only
catchpoint-configurator list --type web

# Search configurations
catchpoint-configurator list --search "health"
```

### apply-template

Apply a configuration template.

```bash
catchpoint-configurator apply-template [OPTIONS] --template TEMPLATE --vars VARS
```

**Options:**

- `--template TEXT`: Template name or path
- `--vars PATH`: Variables file path
- `--output PATH`: Output file path
- `--overwrite`: Overwrite existing output file

**Examples:**

```bash
# Apply a template with variables
catchpoint-configurator apply-template --template web-test --vars vars.yaml

# Apply template with custom output
catchpoint-configurator apply-template --template web-test --vars vars.yaml --output config.yaml
```

### update

Update existing configurations.

```bash
catchpoint-configurator update [OPTIONS] PATH
```

**Options:**

- `--dry-run`: Show what would be updated
- `--force`: Force update even if validation fails
- `--skip-validation`: Skip configuration validation

**Examples:**

```bash
# Update a configuration
catchpoint-configurator update config.yaml

# Dry run update
catchpoint-configurator update --dry-run config.yaml
```

### delete

Delete configurations.

```bash
catchpoint-configurator delete [OPTIONS] NAME
```

**Options:**

- `--force`: Force deletion without confirmation
- `--recursive`: Delete all child configurations
- `--dry-run`: Show what would be deleted

**Examples:**

```bash
# Delete a configuration
catchpoint-configurator delete "My Test"

# Force delete
catchpoint-configurator delete --force "My Test"
```

### export

Export configurations.

```bash
catchpoint-configurator export [OPTIONS] PATH
```

**Options:**

- `--format FORMAT`: Export format (yaml, json)
- `--include-secrets`: Include sensitive data
- `--filter TEXT`: Filter by name or type

**Examples:**

```bash
# Export configurations
catchpoint-configurator export configs/

# Export in JSON format
catchpoint-configurator export --format json configs/
```

### import

Import configurations.

```bash
catchpoint-configurator import [OPTIONS] PATH
```

**Options:**

- `--format FORMAT`: Import format (yaml, json)
- `--dry-run`: Show what would be imported
- `--skip-validation`: Skip configuration validation

**Examples:**

```bash
# Import configurations
catchpoint-configurator import configs/

# Dry run import
catchpoint-configurator import --dry-run configs/
```

## Environment Variables

The following environment variables can be used instead of command-line options:

- `CATCHPOINT_CLIENT_ID`: Catchpoint Client ID
- `CATCHPOINT_CLIENT_SECRET`: Catchpoint Client Secret
- `CATCHPOINT_DEBUG`: Enable debug logging (true/false)
- `CATCHPOINT_TIMEOUT`: Default timeout in seconds

## Exit Codes

- `0`: Success
- `1`: General error
- `2`: Configuration error
- `3`: Validation error
- `4`: API error
- `5`: Authentication error
