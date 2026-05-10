# VLAN / Subnet Calculator

A browser-based tool for network engineers and students to calculate subnets, usable host ranges, broadcast addresses, and VLAN segmentation from any IP range.

**[Live Demo →](https://YOUR_USERNAME.github.io/YOUR_REPO/)**

---

## Features

- Parses CIDR notation (`10.0.0.0/16`) and dotted subnet mask (`10.0.0.0 255.255.0.0`)
- Computes network address, subnet mask, broadcast address, and total usable hosts
- Auto-subdivides a network or lets you pick the sub-prefix (`/24` through `/30`)
- Assigns incremental VLAN IDs to each subnet
- Displays a per-subnet table with network, usable range, broadcast, and host count
- One-click copy on any network address or usable range
- Visualizes address space utilization per VLAN
- Export full subnet table to CSV

## Usage

No install, no dependencies — just open the file.

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Open in browser
open vlan_subnet_calculator.html
```

Or open the file directly in any browser — it runs entirely client-side.

### Input formats

| Format | Example |
|--------|---------|
| CIDR | `192.168.0.0/24` |
| Dotted mask | `192.168.0.0 255.255.255.0` |

### Controls

| Control | Description |
|---------|-------------|
| Subnet into | Choose the sub-prefix to divide the network into (auto-detected by default) |
| VLAN start ID | First VLAN ID — increments by 10 (or 1 if start is 1) |
| Calculate | Run the calculation (also triggered by pressing Enter) |
| Reset | Clear all inputs and output |
| Export CSV | Download the full subnet table as a `.csv` file |

## Examples

| Input | Sub-prefix | Result |
|-------|-----------|--------|
| `10.0.0.0/8` | `/24` | 256 subnets, 254 hosts each |
| `192.168.1.0/24` | `/27` | 8 subnets, 30 hosts each |
| `172.16.0.0/12` | `/24` | 4,096 subnets, 254 hosts each |

## Tech stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox) |
| Logic | Vanilla JavaScript (bitwise IP math) |
| Fonts | JetBrains Mono, Syne (Google Fonts) |
| Hosting | GitHub Pages |

No frameworks. No npm. No build step.

## Deploying to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Save — your app is live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`

## License

MIT — free to use, modify, and distribute.
