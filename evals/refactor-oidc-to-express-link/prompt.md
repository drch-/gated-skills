Refactor this Python snippet from my Cloud Run caller service so it uses a Cloud Run Express Link configured with `--matches-hostname="pricing-svc"` instead of manual OIDC authentication. Also explain one critical HTTP header mistake that would silently break Express Link token injection.

```python
import requests
from google.auth.transport.requests import Request
from google.oauth2 import id_token

DEST_URL = "https://pricing-svc-123456789.us-central1.run.app"

def get_price(sku: str) -> dict:
    token = id_token.fetch_id_token(Request(), DEST_URL)
    resp = requests.get(
        f"{DEST_URL}/prices/{sku}",
        headers={"Authorization": f"Bearer {token}"},
        timeout=10,
    )
    resp.raise_for_status()
    return resp.json()
```
