# XDP Firewall

This project is an XDP-based firewall implementation for Linux, leveraging eBPF for high-performance packet filtering and manipulation. It includes modules for rule management, packet forwarding, monitoring, and traffic generation, as well as utilities for building, installing, and managing the firewall.

## Features
- High-performance packet filtering using XDP/eBPF
- Modular design: loader, rule_add, rule_del, xdp, and more
- Utilities for building, cleaning, and installing
- Example configuration and systemd service files
- Extensive documentation and example scripts

## Directory Structure
- `build/` - Build artifacts and loader/rule modules
- `modules/xdp-tools/` - XDP tools and libraries
- `other/` - Service files
- `scripts/` - Build, install, and utility scripts
- `src/` - Source code for firewall modules

## Getting Started
1. **Clone the repository:**
   ```sh
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. **Build the project:**
   ```sh
   cd Firewall
   ./scripts/build.sh
   ```
3. **Install:**
   ```sh
   sudo ./scripts/install.sh
   ```
4. **Configure:**
   Edit `xdpfw.conf.example` as needed and copy to `/etc/xdpfw.conf`.

## Requirements
- Linux with XDP/eBPF support
- GCC, Clang, Make
- Root privileges for installation

## License
See `LICENSE.md` for details.

## Contributing
Pull requests and issues are welcome!
