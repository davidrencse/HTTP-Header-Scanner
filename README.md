# HeaderScan

HeaderScan is a small FastAPI application that audits a URL's HTTP response
headers for missing or weak browser security controls. It follows redirects,
records response evidence and produces an explainable score out of 100.

## Audited controls

| Control | Weight |
| --- | ---: |
| Content-Security-Policy | 20 |
| Strict-Transport-Security | 15 |
| X-Frame-Options / CSP frame-ancestors | 10 |
| X-Content-Type-Options | 10 |
| Referrer-Policy | 10 |
| Permissions-Policy | 10 |
| Cross-Origin-Opener-Policy | 7 |
| Cross-Origin-Resource-Policy | 5 |
| Cross-Origin-Embedder-Policy | 5 |
| Server disclosure | 4 |
| Cookie security flags | 4 |

The score is a directional hardening signal, not proof that a site is secure.
COOP, CORP and COEP are context-dependent and may not be appropriate for every
application.

## Run locally

Python 3.11 or newer is required.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
uvicorn app.main:app --reload
```

Open <http://127.0.0.1:8000>. Interactive API documentation is available at
<http://127.0.0.1:8000/api/docs>.

## Run with Docker

```powershell
docker build -t headerscan .
docker run --rm -p 8000:8000 headerscan
```

## Private targets and SSRF protection

Private, loopback, link-local and reserved IP addresses are blocked by default,
including after each redirect. To scan a service you control on a private
network, run the application locally and explicitly enable:

```powershell
$env:ALLOW_PRIVATE_TARGETS = "true"
uvicorn app.main:app --reload
```

Do not enable this option on a publicly accessible deployment.

## Tests

```powershell
pytest
```

"# HTTP-Header-Scanner" 
