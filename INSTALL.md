# Installation of langchain-mercadopago-link

## Installation from PyPI (when published)

```bash
pip install langchain-mercadopago-link
```

## Installation from Source Code (development)

To install the library locally during development:

```bash
# Navigate to the library folder
cd langchain-mercadopago-link

# Install in development mode
pip install -e .

# Or install directly
pip install .
```

## Installation in FastAPI Project

To use the library in your FastAPI project, you have two options:

### Option 1: Local Installation (development)

```bash
# From the langchain-api project root
pip install -e ../langchain-mercadopago-link
```

### Option 2: Add to requirements.txt

If the library is in a relative folder:

```txt
# In requirements.txt, add:
-e ../langchain-mercadopago-link
```

Or if it's in the same parent directory:

```txt
-e ../langchain-mercadopago-link
```

## Verify Installation

```python
from langchain_mercadopago_link import MercadoPagoPaymentTool

# If there's no error, installation was successful
print("Library installed correctly")
```

## Publish to PyPI (future)

When you want to publish the library to PyPI:

```bash
# Install build tools
pip install build twine

# Build the package
python -m build

# Upload to PyPI (requires account and token)
python -m twine upload dist/*
```
