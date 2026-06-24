# EdgeDNS DNSSEC Jupyter Notebook

This project contains a Jupyter notebook for querying Akamai EdgeDNS and inspecting zones with DNSSEC issues.

The notebook currently focuses on two steps:

1. List EdgeDNS zones filtered to DNSSEC `warning` and `error` states.
2. Fetch per-zone DNSSEC status details and print the zone plus alert code, for example `example.com:PARENT_DS_MISSING`. If error is OLD_DNSEY it will print new DNSSEC key info.

## Requirements

- `uv`
- Python `3.14` or newer
- An Akamai API client with EdgeDNS API access
- A valid `~/.edgerc` file

The project dependencies are declared in [pyproject.toml](/Users/jgrinwis/Documents/programming/edns-dnssec-jupyter/pyproject.toml).

## Install uv

`uv` is published by Astral and can be installed in several ways. The official installation guide is here:

- https://docs.astral.sh/uv/getting-started/installation/

Choose one installation method for your platform.

### macOS

#### Option 1: Homebrew

```bash
brew install uv
```

This is usually the simplest option on macOS if you already use Homebrew.

#### Option 2: Standalone installer

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

If `curl` is not available:

```bash
wget -qO- https://astral.sh/uv/install.sh | sh
```

### Linux

#### Option 1: Standalone installer

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### Option 2: pip

```bash
pip install uv
```

### Windows

#### Option 1: Scoop

```powershell
scoop install main/uv
```

#### Option 2: Standalone installer

Use the Windows installer documented in the official uv installation guide:

- https://docs.astral.sh/uv/getting-started/installation/

#### Option 3: pipx

```powershell
pipx install uv
```

### Verify the installation

After installing, confirm that `uv` is available:

```bash
uv --version
```

If the command is not found, restart your shell or ensure the install location is on your `PATH`.

## Install Python with uv

This project requires Python `3.14` or newer. If your machine does not already have a compatible version, install one with `uv`:

```bash
uv python install 3.14
```

You can verify the interpreter list with:

```bash
uv python list
```

## Clone the repository

Clone the project and change into the project directory:

```bash
git clone https://github.com/<your-org>/edns-dnssec-jupyter.git
cd edns-dnssec-jupyter
```

If you are using a fork or internal repository, replace the clone URL with the correct one.

## Project setup

From the project directory, create or sync the environment:

```bash
uv sync
```

This will install the dependencies declared in [pyproject.toml](/Users/jgrinwis/Documents/programming/edns-dnssec-jupyter/pyproject.toml), including:

- `edgegrid-python`
- `jupyter`

## Akamai authentication

The notebook expects Akamai EdgeGrid credentials in `~/.edgerc`.

Example:

```ini
[default]
host = your-host.luna.akamaiapis.net
client_token = your-client-token
client_secret = your-client-secret
access_token = your-access-token
```

You can optionally choose a non-default section:

```bash
export AKAMAI_EDGEGRID_SECTION=some_section
```

If you need to work in another Akamai account, set an account switch key:

```bash
export AKAMAI_ACCOUNT_SWITCH_KEY="1-2345:A-BCDE"
```

## Running the notebook

Start Jupyter Lab with `uv`:

```bash
uv run jupyter lab validate-dnssec.ipynb
```

Open [validate-dnssec.ipynb](/Users/jgrinwis/Documents/programming/edns-dnssec-jupyter/validate-dnssec.ipynb) and run the cells in order.

## Notebook workflow

The notebook is structured in three main steps.

### 1. Create an authenticated EdgeGrid session

The first code cell:

- Reads `~/.edgerc`
- Loads the configured section
- Creates a `requests.Session`
- Attaches `EdgeGridAuth`

### 2. Collect zones with DNSSEC issues

The next code cell calls:

```text
GET /config-dns/v2/zones
```

with query parameters equivalent to:

```text
showAll=true&dnsSecStatus=warning&dnsSecStatus=error
```

This produces a `problem_zones` list containing only zones already identified by EdgeDNS as having DNSSEC issues.

### 3. Fetch DNSSEC details in batches

The DNSSEC details cell:

- Extracts zone names from `problem_zones`
- Splits them into batches of `100`
- Calls:

```text
POST /config-dns/v2/zones/dns-sec-status
```

- Prints one line per alert in this format:

```text
example.com:PARENT_DS_MISSING
```

## Common commands

Sync dependencies:

```bash
uv sync
```

Run Jupyter Lab:

```bash
uv run jupyter lab validate-dnssec.ipynb
```

Run a one-off Python command inside the project environment:

```bash
uv run python --version
```

Upgrade `uv`

If you installed `uv` with the standalone installer:

```bash
uv self update
```

If you installed it through a package manager, use that package manager's upgrade command instead.

## Troubleshooting

### `uv: command not found`

- Restart your shell.
- Confirm `uv` is installed with the method you chose.
- Check whether the install path was added to `PATH`.

### Python 3.14 is unavailable

Install it explicitly:

```bash
uv python install 3.14
```

Then rerun:

```bash
uv sync
```

### EdgeDNS API returns `403 Forbidden`

This usually means one of these is wrong:

- The API client does not have the required EdgeDNS grants.
- The wrong `~/.edgerc` section is selected.
- An `AKAMAI_ACCOUNT_SWITCH_KEY` is required and has not been set.
- The account switch key is valid but the client still lacks access in that account.

### The notebook finds no zones

Possible reasons:

- There are currently no zones with DNSSEC `warning` or `error` status.
- The API user cannot see the target contracts or groups.
- The account switch key points to the wrong account.

## References

- uv installation: https://docs.astral.sh/uv/getting-started/installation/
- EdgeDNS API reference: https://techdocs.akamai.com/edge-dns/reference/edge-dns-api
- List zones: https://techdocs.akamai.com/edge-dns/reference/get-zones
- Get DNSSEC status: https://techdocs.akamai.com/edge-dns/reference/post-zones-dns-sec-status
