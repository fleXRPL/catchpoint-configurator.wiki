# Configuration Guide

This guide provides detailed information about the configuration options available in Catchpoint Configurator.

## Configuration File Format

Catchpoint Configurator supports both YAML and JSON formats. YAML is recommended for better readability and maintainability.

## Basic Configuration Structure

```yaml
version: "1.0"
tests:
  - name: "Test Name"
    type: "test_type"
    # ... test-specific configuration
```

## Test Types and Their Configurations

### Web Tests

```yaml
tests:
  - name: "Website Monitoring"
    type: "web"
    url: "https://example.com"
    frequency: 5 # minutes
    timeout: 30 # seconds
    nodes:
      - "US - New York"
      - "EU - London"
    browser:
      type: "chrome"
      viewport: "1920x1080"
    steps:
      - action: "navigate"
        url: "https://example.com"
      - action: "click"
        selector: "#login-button"
    alerts:
      - name: "Response Time Alert"
        metric: "response_time"
        threshold: 3000
        operator: ">"
        recipients:
          - email: "alerts@example.com"
```

### API Tests

```yaml
tests:
  - name: "API Health Check"
    type: "api"
    url: "https://api.example.com/health"
    method: "GET"
    headers:
      Authorization: "Bearer {{API_TOKEN}}"
    body: |
      {
        "query": "test"
      }
    frequency: 1
    nodes:
      - "US - New York"
    assertions:
      - type: "status_code"
        value: 200
      - type: "response_time"
        threshold: 1000
    alerts:
      - name: "API Error Alert"
        metric: "error_rate"
        threshold: 1
        operator: ">"
```

### DNS Tests

```yaml
tests:
  - name: "DNS Resolution"
    type: "dns"
    domain: "example.com"
    record_type: "A"
    frequency: 5
    nodes:
      - "US - New York"
    assertions:
      - type: "response_time"
        threshold: 100
      - type: "record_exists"
        value: true
```

### Transaction Tests

```yaml
tests:
  - name: "Login Flow"
    type: "transaction"
    frequency: 5
    nodes:
      - "US - New York"
    steps:
      - name: "Load Login Page"
        url: "https://example.com/login"
        method: "GET"
      - name: "Submit Login"
        url: "https://example.com/api/login"
        method: "POST"
        body:
          username: "{{TEST_USER}}"
          password: "{{TEST_PASS}}"
      - name: "Verify Dashboard"
        url: "https://example.com/dashboard"
        method: "GET"
        assertions:
          - type: "status_code"
            value: 200
```

## Alert Configuration

Alerts can be configured for various metrics:

```yaml
alerts:
  - name: "Response Time Alert"
    metric: "response_time"
    threshold: 3000
    operator: ">" # >, <, >=, <=, ==, !=
    window: "5m" # Alert window
    recipients:
      - email: "alerts@example.com"
      - slack: "#monitoring"
    severity: "warning" # warning, critical, info
```

## Dashboard Configuration

```yaml
dashboards:
  - name: "Service Health"
    layout: "grid"
    widgets:
      - type: "uptime"
        title: "Service Uptime"
        test_id: "{{TEST_ID}}"
        refresh: "5m"
      - type: "response_time"
        title: "Response Time"
        test_id: "{{TEST_ID}}"
        refresh: "1m"
```

## Template Variables

Use variables in your configurations:

```yaml
vars:
  API_TOKEN: "{{API_TOKEN}}"
  TEST_USER: "{{TEST_USER}}"
  TEST_PASS: "{{TEST_PASS}}"
```

## Best Practices

1. **Version Control**

   - Always use version control for your configurations
   - Include configuration files in your CI/CD pipeline

2. **Security**

   - Never commit sensitive data
   - Use environment variables for secrets
   - Use template variables for sensitive information

3. **Organization**

   - Group related tests together
   - Use meaningful names and descriptions
   - Document complex configurations

4. **Monitoring**
   - Set appropriate alert thresholds
   - Use multiple nodes for redundancy
   - Configure proper alert windows

## Validation

Validate your configurations before deployment:

```bash
catchpoint-configurator validate config.yaml
```

## Examples

See the [Examples](Examples) page for more configuration examples and use cases.
