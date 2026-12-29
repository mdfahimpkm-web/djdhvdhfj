# GuildGlory

Installation and setup instructions for the GuildGlory project.

## Project Files

The uploaded project files are stored unchanged in `public/assets/aistudio/`:

- `main_89675591.py` — Main entry point and web server
- `account_creator_155440f2.py`
- `match_engine_d3e21eea.py`
- `packet_ids_e2092706.py`
- `game_proto_pb2_368ca898.py`
- `guild_info_pb2_412dbc4f.py`
- `guild_req_pb2_64864d0d.py`
- `match_proto_pb2_51391dd2.py`
- `index_22f0aa5a.html`
- `login_4d58e868.html`
- `dashboard_9e9020da.html`
- `admin_0b84557f.html`
- `requirements_5d2fcc6b.txt`

## Prerequisites

- Python 3.9 or higher
- `pip`

## Installation

1. Clone this repository:

```bash
git clone <your-repository-url>
cd <repository-folder>
```

2. (Recommended) Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install Python dependencies:

```bash
pip install -r public/assets/aistudio/requirements_5d2fcc6b.txt
```

## Configuration

For security reasons, sensitive local data files are excluded via `.gitignore` and must be provided locally before running:

- `accounts.json` (excluded: `accounts_27f1b567.json`)
- `token_cache.json` (excluded: `token_cache_f924f161.json`)
- `devices.json` (excluded: `devices_67b15532.json`)
- `proxy.txt` (excluded: `proxy_46cf6a70.txt`)

Environment variables used by `main_89675591.py`:

- `PORT` — Web server port (default: `20000`)
- `ADMIN_PASSWORD` — Admin login password
- `AUTO_JOIN_CLAN_ID` — Optional clan ID configuration

Example (Linux/macOS):

```bash
export PORT=20000
export ADMIN_PASSWORD="your-strong-password"
```

## Running the Project

```bash
python3 public/assets/aistudio/main_89675591.py
```

Note: If your local deployment expects the original filenames without hashed suffixes (such as `accounts.json`, `main.py`, `requirements.txt`), keep your local directory structure matching what the scripts import.
