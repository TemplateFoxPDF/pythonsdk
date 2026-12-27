# TemplateFox Python SDK

Official Python SDK for [TemplateFox](https://templatefox.com) - Generate PDFs from HTML templates via API.

[![PyPI version](https://badge.fury.io/py/templatefox.svg)](https://pypi.org/project/templatefox/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Installation

```bash
pip install templatefox
```

Or with poetry:

```bash
poetry add templatefox
```

## Quick Start

Get your API key from the [dashboard](https://app.templatefox.com/dashboard/api).

```python
from templatefox import ApiClient, Configuration
from templatefox.api import PDFApi
from templatefox.models import CreatePdfRequest

# Initialize the client
config = Configuration()
config.api_key['ApiKeyAuth'] = 'your-api-key'

with ApiClient(config) as client:
    api = PDFApi(client)

    # Generate a PDF
    response = api.create_pdf(
        CreatePdfRequest(
            template_id='YOUR_TEMPLATE_ID',
            data={
                'name': 'John Doe',
                'invoice_number': 'INV-001',
                'total_amount': 150.00,
            }
        )
    )

    print(f'PDF URL: {response.url}')
    print(f'Credits remaining: {response.credits_remaining}')
```

## Features

- **Template-based PDF generation** - Create templates with dynamic variables, generate PDFs with your data
- **Signed download URLs** - Each PDF comes back as a signed URL with a configurable expiration
- **S3 integration** - Upload generated PDFs directly to your own S3-compatible storage
- **Type hints** - Full type annotations for IDE support

## API Methods

### PDF Generation

```python
from templatefox.models import CreatePdfRequest

# Generate PDF and get URL
response = api.create_pdf(
    CreatePdfRequest(
        template_id='TEMPLATE_ID',
        data={'name': 'John Doe'},
        expiration=86400,        # URL expiration in seconds (default: 24h)
        filename='invoice-001'   # Custom filename
    )
)
```

`create_pdf` only parses JSON, so it cannot return the `binary` export type. To get the PDF bytes
in the response itself, use `create_pdf_without_preload_content`. It does not raise on HTTP errors,
so check the status:

```python
raw = api.create_pdf_without_preload_content(
    CreatePdfRequest(
        template_id='TEMPLATE_ID',
        data={'name': 'John Doe'},
        export_type='binary'
    )
)
if raw.status != 200:
    raise RuntimeError(f'{raw.status}: {raw.data.decode()}')

with open('invoice.pdf', 'wb') as f:
    f.write(raw.data)
```

### Templates

```python
from templatefox.api import TemplatesApi

templates_api = TemplatesApi(client)

# List all templates
templates = templates_api.list_templates()
for template in templates.templates:
    print(f'{template.id}: {template.name}')

# Get template fields
fields = templates_api.get_template_fields(template_id='TEMPLATE_ID')
for field in fields:
    print(f'{field.key}: {field.type} (required: {field.required})')
```

### Account

```python
from templatefox.api import AccountApi

account_api = AccountApi(client)

# Get account info
account = account_api.get_account()
print(f'Credits: {account.credits}')
print(f'Email: {account.email}')

# List transactions
transactions = account_api.list_transactions(limit=100, offset=0)
for tx in transactions.transactions:
    print(f'{tx.transaction_type}: {tx.credits} credits')
```

### S3 Integration

```python
from templatefox.api import IntegrationsApi
from templatefox.models import S3ConfigRequest

integrations_api = IntegrationsApi(client)

# Save S3 configuration
integrations_api.save_s3_config(
    S3ConfigRequest(
        endpoint_url='https://s3.amazonaws.com',
        access_key_id='AKIAIOSFODNN7EXAMPLE',
        secret_access_key='your-secret-access-key',
        bucket_name='my-pdf-bucket',
        default_prefix='generated/pdfs/'
    )
)

# Test connection
test = integrations_api.test_s3_connection()
print(f'Connection: {"OK" if test.success else "Failed"}')
```

## Configuration

```python
from templatefox import Configuration

config = Configuration(
    host='https://api.templatefox.com',  # Default API URL
)
config.api_key['ApiKeyAuth'] = 'your-api-key'

# Or use environment variable
import os
config.api_key['ApiKeyAuth'] = os.environ.get('TEMPLATEFOX_API_KEY')
```

## Error Handling

```python
from templatefox.exceptions import ApiException

try:
    response = api.create_pdf(CreatePdfRequest(template_id='TEMPLATE_ID', data={}))
except ApiException as e:
    if e.status == 401:
        print('Invalid API key')
    elif e.status == 402:
        print('Insufficient credits')
    elif e.status == 403:
        print('Template not found or not accessible with this API key')
    else:
        print(f'Error {e.status}: {e.body}')
```

## Using with asyncio

The client is synchronous. In an asyncio application, run the calls in a worker thread:

```python
import asyncio
from templatefox import ApiClient, Configuration
from templatefox.api import PDFApi
from templatefox.models import CreatePdfRequest

async def generate_pdfs():
    config = Configuration()
    config.api_key['ApiKeyAuth'] = 'your-api-key'

    with ApiClient(config) as client:
        api = PDFApi(client)
        response = await asyncio.to_thread(
            api.create_pdf,
            CreatePdfRequest(template_id='TEMPLATE_ID', data={'name': 'John Doe'})
        )
        print(response.url)

asyncio.run(generate_pdfs())
```

## Documentation

- [API Documentation](https://templatefox.com/docs)
- [Swagger UI](https://api.templatefox.com/docs)
- [Get your API key](https://app.templatefox.com/dashboard/api)

## Support

- Email: support@templatefox.com
- Issues: [GitHub Issues](https://github.com/TemplateFoxPDF/pythonsdk/issues)

## License

MIT License - see [LICENSE](LICENSE) for details.
