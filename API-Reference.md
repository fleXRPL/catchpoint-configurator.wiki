# API Reference

This document provides a comprehensive reference for the Catchpoint Configurator Python API.

## Core Classes

### CatchpointConfigurator

The main class for interacting with Catchpoint Configurator.

```python
from catchpoint_configurator import CatchpointConfigurator

# Initialize the configurator
configurator = CatchpointConfigurator(
    client_id: str,
    client_secret: str,
    debug: bool = False,
    timeout: int = 300
)
```

#### Methods

##### deploy

```python
def deploy(
    self,
    config_path: Union[str, Path],
    dry_run: bool = False,
    force: bool = False,
    skip_validation: bool = False,
    parallel: bool = False,
    timeout: Optional[int] = None
) -> Dict[str, Any]:
    """Deploy a configuration file or directory.

    Args:
        config_path: Path to configuration file or directory
        dry_run: Show what would be deployed without making changes
        force: Force deployment even if validation fails
        skip_validation: Skip configuration validation
        parallel: Enable parallel deployment
        timeout: Deployment timeout in seconds

    Returns:
        Dict containing deployment results

    Raises:
        ValidationError: If configuration validation fails
        DeploymentError: If deployment fails
    """
```

##### validate

```python
def validate(
    self,
    config_path: Union[str, Path],
    strict: bool = False,
    schema_path: Optional[Union[str, Path]] = None,
    output_format: str = "text"
) -> Dict[str, Any]:
    """Validate a configuration file or directory.

    Args:
        config_path: Path to configuration file or directory
        strict: Enable strict validation
        schema_path: Path to custom validation schema
        output_format: Output format (json, yaml, text)

    Returns:
        Dict containing validation results

    Raises:
        ValidationError: If validation fails
    """
```

##### list

```python
def list(
    self,
    test_type: Optional[str] = None,
    status: Optional[str] = None,
    format: str = "table",
    search: Optional[str] = None
) -> Dict[str, Any]:
    """List existing configurations.

    Args:
        test_type: Filter by test type
        status: Filter by status
        format: Output format (table, json, yaml)
        search: Search by name or description

    Returns:
        Dict containing list results
    """
```

##### apply_template

```python
def apply_template(
    self,
    template: Union[str, Path],
    vars_path: Union[str, Path],
    output_path: Optional[Union[str, Path]] = None,
    overwrite: bool = False
) -> Dict[str, Any]:
    """Apply a configuration template.

    Args:
        template: Template name or path
        vars_path: Variables file path
        output_path: Output file path
        overwrite: Overwrite existing output file

    Returns:
        Dict containing template application results

    Raises:
        TemplateError: If template application fails
    """
```

##### update

```python
def update(
    self,
    config_path: Union[str, Path],
    dry_run: bool = False,
    force: bool = False,
    skip_validation: bool = False
) -> Dict[str, Any]:
    """Update existing configurations.

    Args:
        config_path: Path to configuration file or directory
        dry_run: Show what would be updated
        force: Force update even if validation fails
        skip_validation: Skip configuration validation

    Returns:
        Dict containing update results

    Raises:
        UpdateError: If update fails
    """
```

##### delete

```python
def delete(
    self,
    name: str,
    force: bool = False,
    recursive: bool = False,
    dry_run: bool = False
) -> Dict[str, Any]:
    """Delete configurations.

    Args:
        name: Configuration name
        force: Force deletion without confirmation
        recursive: Delete all child configurations
        dry_run: Show what would be deleted

    Returns:
        Dict containing deletion results

    Raises:
        DeletionError: If deletion fails
    """
```

##### export

```python
def export(
    self,
    path: Union[str, Path],
    format: str = "yaml",
    include_secrets: bool = False,
    filter: Optional[str] = None
) -> Dict[str, Any]:
    """Export configurations.

    Args:
        path: Export path
        format: Export format (yaml, json)
        include_secrets: Include sensitive data
        filter: Filter by name or type

    Returns:
        Dict containing export results

    Raises:
        ExportError: If export fails
    """
```

##### import_config

```python
def import_config(
    self,
    path: Union[str, Path],
    format: str = "yaml",
    dry_run: bool = False,
    skip_validation: bool = False
) -> Dict[str, Any]:
    """Import configurations.

    Args:
        path: Import path
        format: Import format (yaml, json)
        dry_run: Show what would be imported
        skip_validation: Skip configuration validation

    Returns:
        Dict containing import results

    Raises:
        ImportError: If import fails
    """
```

## Configuration Classes

### TestConfig

Base class for test configurations.

```python
from catchpoint_configurator.config import TestConfig

class WebTestConfig(TestConfig):
    """Web test configuration."""

    def __init__(
        self,
        name: str,
        url: str,
        frequency: int,
        nodes: List[str],
        browser: Optional[Dict[str, Any]] = None,
        steps: Optional[List[Dict[str, Any]]] = None,
        alerts: Optional[List[Dict[str, Any]]] = None
    ):
        """Initialize web test configuration.

        Args:
            name: Test name
            url: Test URL
            frequency: Test frequency in minutes
            nodes: List of test nodes
            browser: Browser configuration
            steps: Test steps
            alerts: Alert configurations
        """
```

### AlertConfig

Alert configuration class.

```python
from catchpoint_configurator.config import AlertConfig

class AlertConfig:
    """Alert configuration."""

    def __init__(
        self,
        name: str,
        metric: str,
        threshold: float,
        operator: str,
        recipients: List[Dict[str, str]],
        window: Optional[str] = None,
        severity: str = "warning"
    ):
        """Initialize alert configuration.

        Args:
            name: Alert name
            metric: Alert metric
            threshold: Alert threshold
            operator: Alert operator
            recipients: Alert recipients
            window: Alert window
            severity: Alert severity
        """
```

## Utility Classes

### ConfigValidator

Configuration validation utility.

```python
from catchpoint_configurator.utils import ConfigValidator

class ConfigValidator:
    """Configuration validator."""

    def __init__(
        self,
        strict: bool = False,
        schema_path: Optional[Union[str, Path]] = None
    ):
        """Initialize validator.

        Args:
            strict: Enable strict validation
            schema_path: Path to custom validation schema
        """

    def validate(
        self,
        config: Dict[str, Any],
        schema: Optional[Dict[str, Any]] = None
    ) -> Dict[str, Any]:
        """Validate configuration.

        Args:
            config: Configuration to validate
            schema: Optional validation schema

        Returns:
            Dict containing validation results

        Raises:
            ValidationError: If validation fails
        """
```

### TemplateRenderer

Template rendering utility.

```python
from catchpoint_configurator.utils import TemplateRenderer

class TemplateRenderer:
    """Template renderer."""

    def __init__(self):
        """Initialize renderer."""

    def render(
        self,
        template: str,
        variables: Dict[str, Any]
    ) -> str:
        """Render template.

        Args:
            template: Template string
            variables: Template variables

        Returns:
            Rendered template

        Raises:
            TemplateError: If rendering fails
        """
```

## Exceptions

### CatchpointConfiguratorError

Base exception for all Catchpoint Configurator errors.

```python
class CatchpointConfiguratorError(Exception):
    """Base exception for Catchpoint Configurator errors."""
    pass
```

### ValidationError

Configuration validation error.

```python
class ValidationError(CatchpointConfiguratorError):
    """Configuration validation error."""
    pass
```

### DeploymentError

Configuration deployment error.

```python
class DeploymentError(CatchpointConfiguratorError):
    """Configuration deployment error."""
    pass
```

### TemplateError

Template application error.

```python
class TemplateError(CatchpointConfiguratorError):
    """Template application error."""
    pass
```

### UpdateError

Configuration update error.

```python
class UpdateError(CatchpointConfiguratorError):
    """Configuration update error."""
    pass
```

### DeletionError

Configuration deletion error.

```python
class DeletionError(CatchpointConfiguratorError):
    """Configuration deletion error."""
    pass
```

### ExportError

Configuration export error.

```python
class ExportError(CatchpointConfiguratorError):
    """Configuration export error."""
    pass
```

### ImportError

Configuration import error.

```python
class ImportError(CatchpointConfiguratorError):
    """Configuration import error."""
    pass
```

## Type Definitions

### Common Types

```python
from typing import Union, Optional, Dict, List, Any
from pathlib import Path

# Common type definitions
ConfigPath = Union[str, Path]
ConfigDict = Dict[str, Any]
NodeList = List[str]
AlertList = List[Dict[str, Any]]
StepList = List[Dict[str, Any]]
```

## Examples

### Basic Usage

```python
from catchpoint_configurator import CatchpointConfigurator

# Initialize configurator
configurator = CatchpointConfigurator(
    client_id="your-client-id",
    client_secret="your-client-secret"
)

# Deploy configuration
result = configurator.deploy("config.yaml")

# Validate configuration
result = configurator.validate("config.yaml")

# List configurations
result = configurator.list(test_type="web")
```

### Advanced Usage

```python
from catchpoint_configurator import CatchpointConfigurator
from catchpoint_configurator.config import WebTestConfig, AlertConfig

# Create test configuration
test_config = WebTestConfig(
    name="My Website",
    url="https://example.com",
    frequency=5,
    nodes=["US - New York", "EU - London"],
    alerts=[
        AlertConfig(
            name="Response Time Alert",
            metric="response_time",
            threshold=3000,
            operator=">",
            recipients=[{"email": "alerts@example.com"}]
        )
    ]
)

# Initialize configurator
configurator = CatchpointConfigurator(
    client_id="your-client-id",
    client_secret="your-client-secret"
)

# Deploy configuration
result = configurator.deploy(test_config)
```

### Error Handling

```python
from catchpoint_configurator import CatchpointConfigurator
from catchpoint_configurator.exceptions import ValidationError, DeploymentError

try:
    configurator = CatchpointConfigurator(
        client_id="your-client-id",
        client_secret="your-client-secret"
    )

    # Validate configuration
    result = configurator.validate("config.yaml")

    # Deploy configuration
    result = configurator.deploy("config.yaml")

except ValidationError as e:
    print(f"Validation error: {e}")
except DeploymentError as e:
    print(f"Deployment error: {e}")
```
