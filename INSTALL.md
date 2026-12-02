# Installation Guide for alphaSSL

## Prerequisites

- Linux (Ubuntu, Debian, CentOS, Fedora, or any Bash 5.0+ compatible system)
- Root or sudo access
- Bash 5.0 or higher
- Internet connection (for downloading dependencies and Let's Encrypt validation)

## System Requirements

```
- RAM: 256 MB minimum
- Storage: 100 MB minimum
- CPU: Any modern processor
- Network: Public IP or domain DNS access
```

## Install Dependencies

### For Ubuntu/Debian:

```bash
sudo apt-get update
sudo apt-get install -y curl socat
```

### For CentOS/RHEL:

```bash
sudo yum install -y curl socat
```

### For Fedora:

```bash
sudo dnf install -y curl socat
```

## Installation Methods

### Method 1: Automated Installation

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/sobhanaz/alpha-ssl/main/alphaSSL.sh)" @ --install
```

### Method 2: Manual Installation

1. Clone the repository:
```bash
git clone https://github.com/sobhanaz/alpha-ssl.git
cd alpha-ssl
```

2. Make the script executable:
```bash
chmod +x alphaSSL.sh
```

3. Run the installer:
```bash
sudo ./alphaSSL.sh --install
```

### Method 3: Direct Usage (Without Installation)

```bash
sudo bash ./alphaSSL.sh <email> <domain> <destination>
```

## Verify Installation

```bash
essl --version
essl --help
```

## Uninstall

```bash
sudo essl --uninstall
```

## Troubleshooting

### Command not found error
- Ensure installation completed: `sudo essl --help`
- Check PATH: `echo $PATH`
- Try full path: `/opt/alphassl/alphaSSL.sh`

### Permission denied
- Ensure script is executable: `chmod +x alphaSSL.sh`
- Use sudo: `sudo essl ...`

### ACME client not found
- Script will auto-install acme.sh or certbot
- Manual install: `sudo apt-get install certbot`

### Certificate validation fails
- Ensure domain DNS is configured correctly
- Check firewall allows port 80 and 443
- Verify domain ownership

For more help, visit: [GitHub Issues](https://github.com/sobhanaz/alpha-ssl/issues)
