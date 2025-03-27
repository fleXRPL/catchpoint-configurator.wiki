# Getting Started with Catchpoint Configurator

This guide will walk you through the process of setting up and using Catchpoint Configurator for the first time.

## Prerequisites

Before you begin, ensure you have:

1. Python 3.9 or higher installed
2. Catchpoint API credentials (Client ID and Client Secret)
3. Proper Catchpoint account permissions
4. Git (for version control integration)

## Installation

1. Install the package using pip:

```bash
pip install catchpoint-configurator
```

2. Verify the installation:

```bash
catchpoint-configurator --version
```

## Configuration Setup

1. Set up your Catchpoint credentials:

```bash
export CATCHPOINT_CLIENT_ID='your-client-id'
export CATCHPOINT_CLIENT_SECRET='your-client-secret'
```

2. Create your first configuration file (`config.yaml`):

```yaml
tests:
  - name: "My Website Monitoring"
    type: "web"
    url: "https://example.com"
    frequency: 5
    nodes:
      - "US - New York"
      - "EU - London"

    alerts:
      - name: "Response Time Alert"
        metric: "response_time"
        threshold: 3000
        operator: ">"
        recipients:
          - email: "alerts@example.com"
```

## Basic Usage

1. Validate your configuration:

```bash
catchpoint-configurator validate config.yaml
```

2. Deploy your configuration:

```bash
catchpoint-configurator deploy config.yaml
```

3. List existing configurations:

```bash
catchpoint-configurator list
```

## Using Templates

1. Create a variables file (`vars.yaml`):

```yaml
name: "Example.com"
url: "https://example.com"
alert_email: "alerts@example.com"
response_time_threshold: 2500
additional_nodes:
  - "EU - London"
  - "APAC - Tokyo"
```

2. Apply a template:

```bash
catchpoint-configurator apply-template --template web-test --vars vars.yaml
```

## Next Steps

- Read the [Configuration Guide](Configuration-Guide) for detailed configuration options
- Explore [Best Practices](Best-Practices) for optimal usage
- Check out [Example Configurations](Examples) for common use cases
- Learn about [CI/CD Integration](CI-CD-Integration) for automated deployments

## Common Tasks

### Creating a Health Check Dashboard

```bash
catchpoint-configurator apply-template --template healthcheck-dashboard --vars service-vars.yaml
```

### Bulk Operations

```bash
catchpoint-configurator deploy configs/
```

### Updating Existing Configurations

```bash
catchpoint-configurator update --config config.yaml
```

## Troubleshooting

If you encounter any issues:

1. Check the [Troubleshooting Guide](Troubleshooting)
2. Review the [CLI Reference](CLI-Reference) for command options
3. Search [GitHub Issues](https://github.com/fleXRPL/catchpoint-configurator/issues)
4. Join our [Discussions](https://github.com/fleXRPL/catchpoint-configurator/discussions)
