# NanoScanner

A web-based vulnerability scanner built to learn about web security. You give it a URL, it checks for common security issues and shows the results in a clean UI.

Built with FastAPI on the backend, Jinja2 templates + vanilla JS on the frontend. All scanners are written from scratch using raw sockets and HTTP requests — no external scanning libraries.


## Screenshots

**Home page**

![Home page](screenshots/home.png)

**Scan in progress**

![Scan in progress](screenshots/scanning.png)

**Scan results**

![Scan results](screenshots/results.png)

**Scan results — aSignOfWar (personal project)**

![Scan results - aSignOfWar](screenshots/results-2.png)


## Getting started

### Prerequisites

- Python 3.10+
- `dig` command (for DNS analysis)

Install `dig` if you don't have it:

```bash
# Debian/Ubuntu
sudo apt install dnsutils

# Fedora/RHEL
sudo dnf install bind-utils

# macOS (included by default)
```

### Clone and run

```bash
git clone https://github.com/lauppv/NanoScanner.git
cd NanoScanner
pip install -r requirements.txt
python3 -m uvicorn server.app:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000` in your browser, paste a URL, and hit Scan.

### Development mode (auto-reload on file changes)

```bash
python3 -m uvicorn server.app:app --host 0.0.0.0 --port 8000 --reload
```


## What it scans for

### Passive analysis (just reads the HTTP response)

- **Security headers** — checks if important headers are missing (CSP, HSTS, X-Frame-Options, etc.)
- **Cookies** — looks for missing Secure, HttpOnly, SameSite flags
- **Server info leaks** — catches headers that expose server version or tech stack
- **SSL/TLS** — expired certs, certs expiring soon, old TLS versions
- **CORS** — checks if the server reflects arbitrary origins or uses wildcard with credentials

### Active analysis (sends requests to the target)

- **Port scanning** — checks 17 common ports, flags risky ones (Redis, MySQL, MongoDB, RDP, etc.)
- **Directory brute-force** — probes ~20 sensitive paths (/admin, /.env, /.git, /backup.zip, etc.)
- **Subdomain enumeration** — resolves ~30 common subdomains, flags dev/internal ones
- **DNS analysis** — checks for missing SPF/DMARC records and zone transfer misconfigs

### Vulnerability detection (sends crafted payloads)

- **SQL injection** — injects payloads in URL parameters, detects database error signatures
- **XSS** — sends script/img payloads, checks if reflected unescaped
- **Open redirect** — tests common redirect parameters with an external URL


## Report

Each finding comes with:
- A severity level (critical / high / medium / low / info)
- What's wrong and why it matters
- How to fix it

Export as JSON or HTML using the buttons after a scan completes. Export is instant — it uses the results already in memory, no extra request needed.


## API

- `GET /` — serves the web UI
- `POST /scan` — takes `{ "url": "https://example.com" }`, returns all findings as JSON


## Project structure

```
server/
  app.py               # FastAPI app, routes, serves the client
  scanner.py            # orchestrator, runs all scanners in sequence
  scanners/
    base.py             # base class every scanner extends
    headers.py          # security headers check
    cookies.py          # cookie flags check
    server_info.py      # server/version leak detection
    ssl_tls.py          # certificate and TLS version check
    cors.py             # CORS misconfiguration check
    ports.py            # port scanning
    directories.py      # directory brute-force
    subdomains.py       # subdomain enumeration
    dns.py              # DNS record analysis (requires dig)
    sqli.py             # SQL injection detection
    xss.py              # reflected XSS detection
    open_redirect.py    # open redirect detection
client/
  templates/
    index.html          # single-page UI
  static/
    style.css           # dark theme
    script.js           # scan requests, result rendering, export
```


## Architecture

- Each scanner is its own class extending `BaseScanner` — adding a new check is just writing a new file and registering it in `scanner.py`
- Findings have a standard shape (`title`, `description`, `severity`, `remediation`) so the frontend doesn't care which scanner produced them
- No external scanning libraries — everything is built from scratch to understand what's happening under the hood
- FastAPI serves both the API and the frontend via Jinja2 templates, no Node needed
- Export is handled client-side (JSON/HTML generated in the browser from cached results)
