# Local Installation of langchain-mercadopago-link

## Update Virtual Environment

If you've copied the `langchain-mercadopago-link` folder inside the `langchain` directory, follow these steps:

### Option 1: Development Mode Installation (Recommended)

From the `langchain` directory:

```bash
# Make sure you're in the virtual environment
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install the library in development mode from the local folder
pip install -e langchain-mercadopago-link
```

The `-e` (editable) flag allows code changes to be reflected immediately without needing to reinstall.

### Option 2: Normal Installation

```bash
# From the langchain directory
pip install langchain-mercadopago-link/
```

### Option 3: Add to requirements.txt

You can add this line to your `requirements.txt`:

```txt
-e ./langchain-mercadopago-link
```

Then install with:

```bash
pip install -r requirements.txt
```

## Verify Installation

```python
# In Python or in a script
from langchain_mercadopago_link import MercadoPagoPaymentTool

# If there's no error, installation was successful
print("Library installed correctly")
```

## Update After Changes

If you make changes to the library and it's installed in development mode (`-e`), changes are reflected automatically. If not, reinstall:

```bash
pip install -e langchain-mercadopago-link --force-reinstall
```

## Uninstall

If you need to uninstall the library:

```bash
pip uninstall langchain-mercadopago-link
```
