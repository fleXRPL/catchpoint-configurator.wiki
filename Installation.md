# Installation Guide

This guide explains how to install and set up Catchpoint Configurator.

## Prerequisites

Before installing Catchpoint Configurator, ensure you have:

- Python 3.9 or higher
- pip (Python package installer)
- Git (for version control)
- Catchpoint API credentials (Client ID and Client Secret)

## Installation Methods

### Using pip (Recommended)

1. Install the package:

   ```bash
   pip install catchpoint-configurator
   ```

2. Verify the installation:
   ```bash
   catchpoint-configurator --version
   ```

### From Source

1. Clone the repository:

   ```bash
   git clone https://github.com/fleXRPL/catchpoint-configurator.git
   cd catchpoint-configurator
   ```

2. Create a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Install the package in development mode:
   ```bash
   pip install -e .
   ```

### Using Docker

1. Pull the Docker image:

   ```bash
   docker pull flexrpl/catchpoint-configurator:latest
   ```

2. Run the container:
   ```bash
   docker run -it --rm \
     -v $(pwd)/configs:/app/configs \
     -e CATCHPOINT_CLIENT_ID=your-client-id \
     -e CATCHPOINT_CLIENT_SECRET=your-client-secret \
     flexrpl/catchpoint-configurator:latest
   ```

## Configuration

### Environment Variables

Set up your Catchpoint credentials using environment variables:

```bash
# Linux/macOS
export CATCHPOINT_CLIENT_ID="your-client-id"
export CATCHPOINT_CLIENT_SECRET="your-client-secret"

# Windows (Command Prompt)
set CATCHPOINT_CLIENT_ID=your-client-id
set CATCHPOINT_CLIENT_SECRET=your-client-secret

# Windows (PowerShell)
$env:CATCHPOINT_CLIENT_ID="your-client-id"
$env:CATCHPOINT_CLIENT_SECRET="your-client-secret"
```

### Configuration File

Create a configuration file (`config.yaml`):

```yaml
client_id: "your-client-id"
client_secret: "your-client-secret"
debug: false
timeout: 300
```

## Development Setup

### Installing Development Dependencies

1. Clone the repository:

   ```bash
   git clone https://github.com/fleXRPL/catchpoint-configurator.git
   cd catchpoint-configurator
   ```

2. Create a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install development dependencies:

   ```bash
   pip install -r requirements-dev.txt
   ```

4. Install the package in development mode:
   ```bash
   pip install -e .
   ```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=catchpoint_configurator

# Run specific test file
pytest tests/test_cli.py
```

### Running Linting

```bash
# Run flake8
flake8

# Run black
black .
```

## Platform-Specific Instructions

### Linux

1. Install Python and pip:

   ```bash
   sudo apt update
   sudo apt install python3 python3-pip python3-venv
   ```

2. Install Catchpoint Configurator:
   ```bash
   pip3 install catchpoint-configurator
   ```

### macOS

1. Install Python and pip using Homebrew:

   ```bash
   brew install python
   ```

2. Install Catchpoint Configurator:
   ```bash
   pip3 install catchpoint-configurator
   ```

### Windows

1. Install Python from [python.org](https://www.python.org/downloads/)

   - Check "Add Python to PATH" during installation

2. Install Catchpoint Configurator:
   ```bash
   pip install catchpoint-configurator
   ```

## Troubleshooting

### Common Issues

1. **Python Version**

   ```bash
   # Check Python version
   python --version

   # If needed, install specific version
   pyenv install 3.9.0
   pyenv global 3.9.0
   ```

2. **pip Installation**

   ```bash
   # Upgrade pip
   python -m pip install --upgrade pip

   # Install from requirements
   pip install -r requirements.txt
   ```

3. **Virtual Environment**

   ```bash
   # Create virtual environment
   python -m venv venv

   # Activate virtual environment
   # On Windows:
   venv\Scripts\activate
   # On Linux/macOS:
   source venv/bin/activate
   ```

4. **Dependencies**

   ```bash
   # Install dependencies
   pip install -r requirements.txt

   # Install development dependencies
   pip install -r requirements-dev.txt
   ```

### Getting Help

If you encounter issues:

1. Check the [Troubleshooting Guide](Troubleshooting)
2. Search [GitHub Issues](https://github.com/fleXRPL/catchpoint-configurator/issues)
3. Join [GitHub Discussions](https://github.com/fleXRPL/catchpoint-configurator/discussions)
4. Review the [Documentation](https://github.com/fleXRPL/catchpoint-configurator/wiki)

## Upgrading

### Using pip

```bash
# Upgrade to latest version
pip install --upgrade catchpoint-configurator

# Upgrade to specific version
pip install catchpoint-configurator==1.0.0
```

### From Source

```bash
# Pull latest changes
git pull origin main

# Reinstall package
pip install -e .
```

## Uninstallation

### Using pip

```bash
pip uninstall catchpoint-configurator
```

### From Source

```bash
# Remove virtual environment
rm -rf venv

# Remove cloned repository
cd ..
rm -rf catchpoint-configurator
```

## Next Steps

After installation:

1. Read the [Getting Started Guide](Getting-Started)
2. Review the [Configuration Guide](Configuration-Guide)
3. Check out the [Examples](Examples)
4. Join the [Community](https://github.com/fleXRPL/catchpoint-configurator/discussions)
