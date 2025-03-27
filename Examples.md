# Examples

This guide provides practical examples of common use cases with Catchpoint Configurator.

## Basic Examples

### Web Test Configuration

```yaml
tests:
  - name: "Website Homepage"
    type: "web"
    url: "https://example.com"
    frequency: 5
    nodes:
      - "US - New York"
      - "EU - London"
    browser:
      type: "chrome"
      viewport: "1920x1080"
    steps:
      - action: "navigate"
        url: "https://example.com"
      - action: "wait"
        selector: "#main-content"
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

### API Test Configuration

```yaml
tests:
  - name: "API Health Check"
    type: "api"
    url: "https://api.example.com/health"
    method: "GET"
    headers:
      Authorization: "Bearer {{API_TOKEN}}"
    frequency: 1
    nodes:
      - "US - New York"
    assertions:
      - type: "status_code"
        value: 200
      - type: "response_time"
        threshold: 1000
      - type: "json_path"
        path: "$.status"
        value: "healthy"
    alerts:
      - name: "API Error Alert"
        metric: "error_rate"
        threshold: 1
        operator: ">"
```

### DNS Test Configuration

```yaml
tests:
  - name: "DNS Resolution"
    type: "dns"
    domain: "example.com"
    record_type: "A"
    frequency: 5
    nodes:
      - "US - New York"
      - "EU - London"
    assertions:
      - type: "response_time"
        threshold: 100
      - type: "record_exists"
        value: true
      - type: "record_count"
        min: 1
        max: 4
    alerts:
      - name: "DNS Resolution Alert"
        metric: "resolution_time"
        threshold: 200
        operator: ">"
```

## Advanced Examples

### Transaction Test with Multiple Steps

```yaml
tests:
  - name: "E-commerce Checkout"
    type: "transaction"
    frequency: 5
    nodes:
      - "US - New York"
    steps:
      - name: "Load Homepage"
        url: "https://example.com"
        method: "GET"
        assertions:
          - type: "status_code"
            value: 200
      - name: "Add to Cart"
        url: "https://example.com/api/cart"
        method: "POST"
        body:
          product_id: "123"
          quantity: 1
        assertions:
          - type: "status_code"
            value: 200
      - name: "Checkout"
        url: "https://example.com/checkout"
        method: "GET"
        assertions:
          - type: "status_code"
            value: 200
      - name: "Submit Order"
        url: "https://example.com/api/orders"
        method: "POST"
        body:
          items: "{{CART_ITEMS}}"
          payment: "{{PAYMENT_INFO}}"
        assertions:
          - type: "status_code"
            value: 201
    alerts:
      - name: "Checkout Failure"
        metric: "error_rate"
        threshold: 5
        operator: ">"
```

### Dashboard Configuration

```yaml
dashboards:
  - name: "Service Health Overview"
    layout: "grid"
    refresh: "5m"
    widgets:
      - type: "uptime"
        title: "Service Uptime"
        test_id: "{{TEST_ID}}"
        position: [0, 0]
        size: [2, 2]
      - type: "response_time"
        title: "Response Time"
        test_id: "{{TEST_ID}}"
        position: [2, 0]
        size: [2, 2]
      - type: "error_rate"
        title: "Error Rate"
        test_id: "{{TEST_ID}}"
        position: [0, 2]
        size: [2, 2]
      - type: "availability_map"
        title: "Global Availability"
        test_id: "{{TEST_ID}}"
        position: [2, 2]
        size: [2, 2]
```

### Template Usage

```yaml
# template.yaml
tests:
  - name: "{{name}}"
    type: "{{type}}"
    url: "{{url}}"
    frequency: { { frequency } }
    nodes: { { nodes } }
    alerts:
      - name: "{{alert_name}}"
        metric: "{{metric}}"
        threshold: { { threshold } }
        operator: "{{operator}}"
        recipients:
          - email: "{{alert_email}}"

# vars.yaml
name: "Example.com"
type: "web"
url: "https://example.com"
frequency: 5
nodes:
  - "US - New York"
  - "EU - London"
alert_name: "Response Time Alert"
metric: "response_time"
threshold: 3000
operator: ">"
alert_email: "alerts@example.com"
```

## CI/CD Integration Examples

### GitHub Actions Workflow

```yaml
name: Deploy Catchpoint Configurations

on:
  push:
    branches: [main]
    paths:
      - "catchpoint/**"

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: "3.9"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install catchpoint-configurator

      - name: Validate configurations
        run: |
          catchpoint-configurator validate catchpoint/configs/

      - name: Deploy configurations
        run: |
          catchpoint-configurator deploy catchpoint/configs/
        env:
          CATCHPOINT_CLIENT_ID: ${{ secrets.CATCHPOINT_CLIENT_ID }}
          CATCHPOINT_CLIENT_SECRET: ${{ secrets.CATCHPOINT_CLIENT_SECRET }}
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any

    environment {
        CATCHPOINT_CLIENT_ID = credentials('catchpoint-client-id')
        CATCHPOINT_CLIENT_SECRET = credentials('catchpoint-client-secret')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh 'catchpoint-configurator validate catchpoint/configs/'
            }
        }

        stage('Deploy') {
            steps {
                sh 'catchpoint-configurator deploy catchpoint/configs/'
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
```

## Monitoring Examples

### Health Check Dashboard

```yaml
dashboards:
  - name: "Service Health"
    layout: "grid"
    refresh: "1m"
    widgets:
      - type: "status"
        title: "Service Status"
        test_id: "{{TEST_ID}}"
        position: [0, 0]
        size: [2, 2]
      - type: "metrics"
        title: "Key Metrics"
        test_id: "{{TEST_ID}}"
        metrics:
          - "response_time"
          - "error_rate"
          - "availability"
        position: [2, 0]
        size: [2, 2]
      - type: "alerts"
        title: "Active Alerts"
        position: [0, 2]
        size: [4, 2]
```

### Multi-Region Monitoring

```yaml
tests:
  - name: "Global Service Check"
    type: "web"
    url: "https://example.com"
    frequency: 5
    nodes:
      - "US - New York"
      - "US - Los Angeles"
      - "EU - London"
      - "EU - Frankfurt"
      - "APAC - Tokyo"
      - "APAC - Singapore"
    alerts:
      - name: "Regional Response Time"
        metric: "response_time"
        threshold: 3000
        operator: ">"
        window: "5m"
      - name: "Regional Availability"
        metric: "availability"
        threshold: 99.9
        operator: "<"
        window: "15m"
```

## Security Examples

### API Authentication

```yaml
tests:
  - name: "Secure API Test"
    type: "api"
    url: "https://api.example.com/secure"
    method: "GET"
    headers:
      Authorization: "Bearer {{API_TOKEN}}"
      X-API-Key: "{{API_KEY}}"
    frequency: 5
    nodes:
      - "US - New York"
    assertions:
      - type: "status_code"
        value: 200
      - type: "header"
        name: "X-Security-Header"
        value: "{{SECURITY_HEADER}}"
```

### SSL Certificate Monitoring

```yaml
tests:
  - name: "SSL Certificate Check"
    type: "ssl"
    domain: "example.com"
    frequency: 24
    nodes:
      - "US - New York"
    assertions:
      - type: "expiration"
        days: 30
      - type: "issuer"
        value: "Let's Encrypt"
      - type: "protocol"
        value: "TLSv1.2"
    alerts:
      - name: "Certificate Expiration"
        metric: "days_until_expiry"
        threshold: 30
        operator: "<"
```
