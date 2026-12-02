# 🔐 alphaSSL - Easy SSL Certificate Management

> **Developed by [Sobhan Azimzadeh](https://github.com/sobhanaz)** | CEO & Technical Leader at [TECSO Digital Agency](https://tecso.team/)

![License](https://img.shields.io/badge/License-GPL%20v3-blue.svg)
![Bash](https://img.shields.io/badge/Bash-5.0+-green.svg)
![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)

---

## 📋 Overview

**alphaSSL** is a powerful, easy-to-use bash script that automates SSL/TLS certificate generation and installation for your domains. It seamlessly supports both single and multiple domains, intelligently selecting between **acme.sh** and **certbot** for optimal certificate delivery.

### Perfect For:
- 🚀 **Panel Administrators** managing Marzban, X-UI, Hiddify, and other proxy panels
- 🔒 **Server Operators** requiring automated SSL management
- 💼 **DevOps Teams** implementing infrastructure automation
- �� **Enterprises** needing scalable certificate management
- 🌐 **Multi-domain deployments** requiring batch certificate operations

---

## ✨ Key Features

- ✅ **Single & Multiple Domain Support** - Handle one or multiple domains in a single command
- 🔄 **Dual ACME Client Support** - Automatically uses acme.sh or certbot based on availability
- 🎛️ **Pre-configured Panel Support** - Direct integration with:
  - Marzban
  - Marzneshin
  - X-UI
  - 3X-UI
  - S-UI
  - Hiddify
- 📁 **Custom Path Support** - Install certificates to any custom directory
- 🎨 **Beautiful CLI Interface** - Color-coded output for better user experience
- ⚡ **Fast & Efficient** - Optimized for performance and minimal dependencies
- 🔐 **Security First** - Uses industry-standard ACME protocols
- 🤖 **Fully Automated** - One-command certificate generation and installation

---

## 🚀 Quick Start

### Installation

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/sobhanaz/alpha-ssl/main/alphaSSL.sh)" @ --install
```

### Basic Usage

```bash
essl <email> <domain1 domain2 ...> <destination>
```

**Parameters:**
- `<email>`: Your email address for Let's Encrypt notifications
- `<domain1 domain2 ...>`: Space-separated list of domains to secure
- `<destination>`: Certificate installation path (or predefined panel name)

---

## 📖 Usage Examples

### 🔹 Single Domain Example

```bash
essl admin@example.com example.com /etc/ssl/certs
```

### 🔹 Multiple Domains Example

```bash
essl admin@example.com domain1.com domain2.com /custom/ssl/path
```

### 🔹 Direct Panel Integration (Marzban)

```bash
essl admin@example.com vpn.example.com marzban
```

### 🔹 Direct Panel Integration (X-UI)

```bash
essl admin@example.com panel.example.com x-ui
```

---

## 🛠️ Advanced Commands

### Upgrade alphaSSL

```bash
essl --upgrade
```

### Display Help

```bash
essl --help
```

---

## 🎛️ Supported Panel Destinations

| Panel Name | Usage |
|-----------|-------|
| **marzban** | `essl email domain marzban` |
| **marzneshin** | `essl email domain marzneshin` |
| **x-ui** | `essl email domain x-ui` |
| **3x-ui** | `essl email domain 3x-ui` |
| **s-ui** | `essl email domain s-ui` |
| **hiddify** | `essl email domain hiddify` |

Or use any **custom path**: `essl email domain /path/to/certs`

---

## 📋 System Requirements

- **OS**: Linux (Ubuntu, Debian, CentOS, Fedora)
- **Permissions**: Root or sudo access required
- **Dependencies**: 
  - Bash 5.0+
  - curl
  - socat
  - certbot or acme.sh

---

## 🔧 Technical Details

### How It Works

1. **Validation**: Validates domain format and user input
2. **Installation**: Automatically installs required dependencies (acme.sh/certbot)
3. **Certificate Generation**: Issues SSL certificates via Let's Encrypt ACME protocol
4. **Installation**: Places certificates in the specified destination
5. **Notifications**: Sends email notifications for certificate events

### Certificate Files Generated

- **privkey.pem** - Private key file
- **fullchain.pem** - Full certificate chain
- **cert.crt** - Certificate file
- **private.key** - Private key backup

---

## 🤝 Developer Information

**Author**: [Sobhan Azimzadeh](https://github.com/sobhanaz)

### About Sobhan

🎯 **CEO & Technical Leader** at [TECSO Digital Agency](https://tecso.team/)

**Technical Expertise:**
- Full-Stack Web Development (Node.js, Python, Go, Rust)
- System Architecture & DevOps (Docker, Kubernetes, AWS)
- Cybersecurity & SSL/TLS Management
- Mobile Development (React Native, Flutter)
- AI/ML Integration & Automation

**Notable Achievements:**
- ✅ 20+ Successful Projects Delivered
- ✅ $2M+ Revenue Generated for Clients
- ✅ 50,000+ Users Across Platforms
- ✅ 99.9% Uptime Guaranteed Systems

---

## 📞 Contact & Social

- **GitHub**: [@sobhanaz](https://github.com/sobhanaz)
- **Telegram**: [@sobhanazimzadeh](https://t.me/sobhanazimzadeh)
- **LinkedIn**: [Sobhan Azimzadeh](https://www.linkedin.com/in/sobhan-azimzadeh-b956aa234)
- **Instagram**: [@sobhan_azimzadeh](https://www.instagram.com/sobhan_azimzadeh)
- **Website**: [TECSO.team](https://tecso.team/)
- **Portfolio**: [cv.tecso.team](https://cv.tecso.team/)

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Support & Contribution

**We don't need financial support, only your ⭐ Star is enough!**

If you find alphaSSL useful:
- ⭐ **Star this repository** on GitHub
- 🍴 **Fork and contribute** improvements
- 🐛 **Report issues** and suggest features
- 📢 **Share** with your network

---

## 🎯 Roadmap & Future Features

- [ ] Web UI Dashboard for certificate management
- [ ] Automated certificate renewal notifications
- [ ] Multi-server synchronization support
- [ ] Advanced logging and monitoring
- [ ] Docker containerization
- [ ] API endpoint for programmatic access

---

## ⚖️ License & Usage

```
alphaSSL - Easy SSL Certificate Management
Copyright (C) 2024 Sobhan Azimzadeh

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

---

<div align="center">

### Made with ❤️ by Sobhan Azimzadeh

**CEO @ TECSO Digital Agency** | Transforming Ideas Into Profitable Digital Solutions

[Portfolio](https://tecso.team/) • [Resume](https://cv.tecso.team/) • [Business](https://github.com/Tecso-Dev) • [GitHub](https://github.com/sobhanaz)

---

*Last Updated: December 2024*

</div>
