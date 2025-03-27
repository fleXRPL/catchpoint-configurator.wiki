# Contributing to Catchpoint Configurator

Thank you for your interest in contributing to Catchpoint Configurator! This guide will help you get started with contributing to the project.

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## Getting Started

### Prerequisites

- Python 3.9 or higher
- Git
- Catchpoint API credentials
- Basic understanding of Python development

### Development Setup

1. Fork the repository:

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

### Development Workflow

1. Create a new branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes:

   - Write code
   - Add tests
   - Update documentation
   - Follow coding standards

3. Run tests:

   ```bash
   pytest
   ```

4. Run linting:

   ```bash
   flake8
   black .
   ```

5. Commit your changes:

   ```bash
   git add .
   git commit -m "feat: your feature description"
   ```

6. Push to your fork:

   ```bash
   git push origin feature/your-feature-name
   ```

7. Create a Pull Request:
   - Go to the GitHub repository
   - Click "New Pull Request"
   - Select your branch
   - Fill in the PR template

## Project Structure

```
catchpoint-configurator/
├── src/
│   └── catchpoint_configurator/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── deployer.py
│       └── utils.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_cli.py
│   ├── test_config.py
│   └── test_deployer.py
├── docs/
│   ├── api/
│   ├── examples/
│   └── wiki/
├── scripts/
├── config/
└── examples/
```

## Coding Standards

### Python Style

- Follow PEP 8 guidelines
- Use type hints
- Write docstrings for all public functions
- Keep functions focused and small
- Use meaningful variable names

### Documentation

- Update relevant documentation
- Add docstrings to new functions
- Update examples if needed
- Keep the WIKI up to date

### Testing

- Write unit tests for new features
- Maintain test coverage
- Use pytest fixtures
- Mock external dependencies

## Pull Request Process

1. **Before Submitting**

   - Run all tests
   - Fix any linting issues
   - Update documentation
   - Add tests for new features

2. **Pull Request Template**

   ```markdown
   ## Description

   Brief description of your changes

   ## Type of Change

   - [ ] Bug fix
   - [ ] New feature
   - [ ] Breaking change
   - [ ] Documentation update

   ## Testing

   - [ ] Unit tests added/updated
   - [ ] Integration tests added/updated
   - [ ] Manual testing completed

   ## Documentation

   - [ ] README updated
   - [ ] WIKI updated
   - [ ] API documentation updated

   ## Checklist

   - [ ] Code follows style guidelines
   - [ ] Tests pass
   - [ ] Documentation updated
   - [ ] Changelog updated
   ```

3. **Review Process**
   - Address review comments
   - Keep commits focused
   - Update PR as needed
   - Request re-review when ready

## Testing

### Running Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_cli.py

# Run with coverage
pytest --cov=catchpoint_configurator

# Run with verbose output
pytest -v
```

### Writing Tests

1. **Unit Tests**

   ```python
   def test_function():
       # Arrange
       input_data = "test"

       # Act
       result = function(input_data)

       # Assert
       assert result == expected
   ```

2. **Integration Tests**
   ```python
   def test_api_integration():
       # Setup
       client = CatchpointClient()

       # Test
       response = client.get_status()

       # Verify
       assert response.status_code == 200
   ```

## Documentation

### API Documentation

- Use Google-style docstrings
- Include type hints
- Document exceptions
- Provide examples

```python
def function(param: str) -> bool:
    """Function description.

    Args:
        param: Parameter description.

    Returns:
        bool: Return value description.

    Raises:
        ValueError: When param is invalid.
    """
    pass
```

### WIKI Updates

- Keep documentation current
- Add examples for new features
- Update troubleshooting guide
- Document breaking changes

## Release Process

1. **Version Bumping**

   ```bash
   # Update version in setup.py
   # Update CHANGELOG.md
   ```

2. **Release Notes**

   - Document breaking changes
   - List new features
   - Note bug fixes
   - Update dependencies

3. **Tagging**
   ```bash
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin v1.0.0
   ```

## Getting Help

### Resources

- [GitHub Issues](https://github.com/fleXRPL/catchpoint-configurator/issues)
- [GitHub Discussions](https://github.com/fleXRPL/catchpoint-configurator/discussions)
- [Documentation](https://github.com/fleXRPL/catchpoint-configurator/wiki)
- [Code of Conduct](CODE_OF_CONDUCT.md)

### Communication

- Use GitHub Issues for bugs
- Use Discussions for questions
- Join community calls
- Follow project updates

## Recognition

### Contributors

- Add your name to CONTRIBUTORS.md
- Update your GitHub profile
- Share your contributions
- Help others contribute

### Maintainers

- Review pull requests
- Help with issues
- Guide new contributors
- Maintain project quality

## License

By contributing, you agree that your contributions will be licensed under the project's MIT License.
