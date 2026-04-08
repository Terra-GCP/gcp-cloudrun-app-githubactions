# API server (Django)

Powered by Django REST Framework.

## Local dev

```
# Create virtualenv
python -m venv venv
source venv/bin/activate

# Copy template env
cp .env.local .env

# Install dependencies
pip install -r requirements.txt

# Prime database with migrations, fixture data
bash scripts/prime_database.sh
```

See [client/README.md](../client/README.md) for UI development when pointing at this API.
