# XMR Miner

A semi-automated Python script for mining XMR (Monero) with configuration protection and wallet monitoring.

## Features

- **Automated Installation**: Downloads and installs XMRig (v6.22.2) automatically
- **Config Protection**: Manages config.json with hash validation and read-only protection
- **Silent Operation**: Runs XMRig in silent/background mode
- **Process Monitoring**: Tracks XMRig process and prompts for restart if terminated
- **Wallet Tracking**: Fetches balance from supportxmr.com and converts to EUR via CoinGecko
- **Resilient Networking**: Implements retry/backoff strategy for all network calls
- **Comprehensive Logging**: Logs all actions (INFO/ERROR levels) to miner.log

## Requirements

- **Python**: 3.8 or higher
- **Dependencies**:
  - `requests`
  - `tqdm`
  - `psutil`
  - `tkinter` (included on Windows by default)
- **Network**: Internet access (required for XMRig download, config retrieval, and API calls)

## How It Works

1. Execute the script: `python xmr_legit.py`
2. Enter name in popup window for consent
3. Downloads config from GitHub (if not already present)
4. Launches XMRig with locked configuration
5. Displays wallet info with XMR/EUR balance (or "unavailable" if error)
6. Monitors XMRig process:
   - If terminated unexpectedly, prompts user to restart or exit
7. Automatically restores config if modified
8. Logs all activity to miner.log

## Implementation Details

| Function | Behavior |
|----------|----------|
| `download_config()` | 3 retry attempts with exponential backoff |
| `get_balance(wallet)` | 5 retry attempts with jitter |
| `get_xmr_price()` | 5 retry attempts with backoff |
| `protect_config()` | Implements write-protection + hash verification |
| `restore_config_if_modified()` | Auto-detects and restores modified configs |
| `launch_xmrig_silently()` | Uses subprocess.Popen with DEVNULL stdout/stderr |
| `is_xmrig_running()` | Uses psutil.process_iter(['name']) |
| `show_wallet_info()` | Fallback to "unavailable" on errors |
| `main()` | Orchestrates workflow and supervision |

## Usage

### Starting the Miner

**Windows PowerShell/CMD:**
```powershell
python c:\path\to\xmr_legit.py
```

### Stopping the Miner

- Close the popup window
- Select "No" when prompted to restart

### View Logs

Open `miner.log` in your text editor to review mining activity and errors.

## ⚠️ Ethical Notice & Legal Disclaimer

**Important**: This script should only be used on machines you own or have explicit authorization to use for mining.

- **Unauthorized mining is malware**: Do not use on machines without permission
- **No rootkit behavior**: This script does not attempt to hide from Task Manager or system monitoring
- **User responsibility**: You are solely responsible for legal and ethical use of this software

Unauthorized cryptocurrency mining violates computer fraud laws in most jurisdictions.

## License

[Add your license here]

## Contributing

[Add contribution guidelines here]