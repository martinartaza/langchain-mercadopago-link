# Testing Guide for langchain-mercadopago-link

## Installing Testing Dependencies

First, make sure you have the testing dependencies installed:

```bash
cd langchain-mercadopago-link
pip install -e ".[dev]"  # If you add a [dev] section in setup.py
# Or install directly:
pip install pytest pytest-cov pytest-asyncio
```

## Test Structure

Tests are organized in the `tests/` folder:

```
tests/
├── __init__.py
├── test_mercadopago_service.py    # Tests for MercadoPago service
└── test_tools.py                   # Tests for LangChain Tool
```

## Running Tests

### Run all tests

From the `langchain-mercadopago-link` project root:

```bash
pytest
```

### Run tests with more details

```bash
pytest -v
```

### Run specific tests

```bash
# A specific file
pytest tests/test_mercadopago_service.py

# A specific class
pytest tests/test_mercadopago_service.py::TestMercadoPagoService

# A specific test
pytest tests/test_mercadopago_service.py::TestMercadoPagoService::test_init
```

### Run tests with coverage

```bash
pytest --cov=langchain_mercadopago_link --cov-report=html
```

This will generate an HTML report in `htmlcov/index.html` that you can open in your browser.

### Run tests in watch mode (if you have pytest-watch installed)

```bash
ptw  # Runs tests automatically when files change
```

## Available Tests

### Service Tests (`test_mercadopago_service.py`)

- `test_init`: Verifies service initialization
- `test_create_payment_link_success`: Test successful link creation
- `test_create_payment_link_error`: Test error handling
- `test_create_payment_link_exception`: Test exception handling

### Tool Tests (`test_tools.py`)

- `test_init`: Verifies tool initialization
- `test_service_property`: Verifies the service property
- `test_run_success`: Test successful execution
- `test_run_error`: Test execution with error
- `test_args_schema`: Verifies the arguments schema

## Notes

- Tests use mocks to avoid real calls to the MercadoPago API
- You don't need real credentials to run the tests
- Tests are designed to be fast and deterministic

## Adding New Tests

To add new tests:

1. Create or edit a file in `tests/` with the `test_` prefix
2. Use the `unittest.mock` class to mock external dependencies
3. Follow the pattern of existing tests
4. Run `pytest` to verify they pass

## Test Example

```python
import pytest
from unittest.mock import Mock, patch
from langchain_mercadopago_link.tools import MercadoPagoPaymentTool

@patch('langchain_mercadopago_link.tools.MercadoPagoService')
def test_my_new_feature(mock_service_class):
    """Test my new feature."""
    # Arrange
    tool = MercadoPagoPaymentTool(access_token="test_token")
    
    # Act
    result = tool._run(...)
    
    # Assert
    assert result == expected_value
```
